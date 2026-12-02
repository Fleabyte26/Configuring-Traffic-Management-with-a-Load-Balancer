# Configuring Traffic Management with a Load Balancer (Cloud Shell version)

Everything below runs in Cloud Shell. Paste one block at a time, top to bottom.

## Known lab traps/bugs (read first)

1. The routing rule YAML in the lab contains the word `Region` three times. It is a placeholder, not a real value. Pasted as-is in the Console, the load balancer fails to create. The blocks below fill in the real region for you.
2. The boot disk step says Version: `debian_image_name`. That is an unfilled placeholder. Use Debian 12 (the block below does).
3. The region and zones change per lab instance. If you build in the wrong region, everything creates fine but the checkpoint scores 0. The Setup block reads them from the instance groups the lab already made, so do not type them by hand.
4. `utility-vm` has no external IP. SSH only works through IAP (the Console SSH button does this for you; the blocks below use `--tunnel-through-iap`).
5. After the load balancer is created, wait 3 to 5 minutes before testing. Early curls hang or return errors while the proxies and health checks come up.
6. Ten curls is a small sample. 6/4 or even 5/5 is normal and does not mean the 70/30 weights are wrong. Run it again.
7. Do not skip the Setup block. Every later block reads the zone and region from files it creates. The error `cat: ... zone1: No such file or directory` followed by `could not parse resource []` means Setup was not run: run it, then repeat the block that failed.
8. The checker lags. If a checkpoint is not green, wait 30-60 seconds and click again.

## Setup

```bash
gcloud config get-value project > ~/project
gcloud compute instance-groups managed list --filter="name=instance-group-1" --format="value(zone.basename())" > ~/zone1
gcloud compute instance-groups managed list --filter="name=instance-group-2" --format="value(zone.basename())" > ~/zone2
cat ~/zone1 | rev | cut -d- -f2- | rev > ~/region
head ~/project ~/zone1 ~/zone2 ~/region
```

You should see four values: your project ID, two different zones, and one region (for example `us-east1-b`, `us-east1-c`, `us-east1`). If any are empty, wait a minute for the lab to finish provisioning and run the block again. If the zones stay empty, read Zone 1 and Zone 2 from the lab's left panel and write them yourself with `echo us-east1-b > ~/zone1` (same for `~/zone2`), then re-run the last two lines.

## Task 1. View the infrastructure and create the test VM

Create `utility-vm` in subnet-a with the fixed internal IP and no external IP:

```bash
gcloud compute instances create utility-vm \
  --zone=`cat ~/zone1` \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --network=my-internal-app \
  --subnet=subnet-a \
  --private-network-ip=10.10.20.50 \
  --no-address
gcloud compute instances list --filter="name=utility-vm" --format="table(name,zone.basename(),networkInterfaces[0].networkIP,status)"
```

You should see `utility-vm`, internal IP `10.10.20.50`, status `RUNNING`.

Verify both backends from the test VM (wait about 30 seconds after the VM is created):

```bash
gcloud compute ssh utility-vm --zone=`cat ~/zone1` --tunnel-through-iap --quiet \
  --command="curl -s 10.10.20.2; echo; echo; curl -s 10.10.30.2; echo"
```

You should see two welcome pages: the first with hostname `instance-group-1-xxxx`, the second with `instance-group-2-xxxx`, each showing a different zone. If SSH fails on the first try, wait 30 seconds and run it again.

Check my progress: Finish setting up the network infrastructure.

## Task 2. Configure the load balancer

Proxy-only subnet:

```bash
gcloud compute networks subnets create my-proxy-subnet \
  --purpose=REGIONAL_MANAGED_PROXY \
  --role=ACTIVE \
  --network=my-internal-app \
  --region=`cat ~/region` \
  --range=10.10.40.0/24
gcloud compute networks subnets list --filter="name=my-proxy-subnet" --format="table(name,region.basename(),ipCidrRange,purpose)"
```

You should see `my-proxy-subnet`, `10.10.40.0/24`, `REGIONAL_MANAGED_PROXY`.

Blue backend (health check, backend service, instance-group-1):

```bash
gcloud compute instance-groups set-named-ports instance-group-1 \
  --named-ports=http:80 --zone=`cat ~/zone1`
gcloud compute health-checks create tcp blue-health-check \
  --region=`cat ~/region` --port=80 \
  --check-interval=10s --timeout=5s \
  --healthy-threshold=2 --unhealthy-threshold=3
gcloud compute backend-services create blue-service \
  --load-balancing-scheme=INTERNAL_MANAGED --protocol=HTTP \
  --health-checks=blue-health-check \
  --health-checks-region=`cat ~/region` \
  --region=`cat ~/region`
gcloud compute backend-services add-backend blue-service \
  --region=`cat ~/region` \
  --instance-group=instance-group-1 \
  --instance-group-zone=`cat ~/zone1` \
  --balancing-mode=UTILIZATION
gcloud compute backend-services list --filter="name=blue-service" --format="table(name,region.basename(),protocol,loadBalancingScheme)"
```

You should see `blue-service`, `HTTP`, `INTERNAL_MANAGED`.

Green backend (health check, backend service, instance-group-2):

```bash
gcloud compute instance-groups set-named-ports instance-group-2 \
  --named-ports=http:80 --zone=`cat ~/zone2`
gcloud compute health-checks create tcp green-health-check \
  --region=`cat ~/region` --port=80 \
  --check-interval=10s --timeout=5s \
  --healthy-threshold=2 --unhealthy-threshold=3
gcloud compute backend-services create green-service \
  --load-balancing-scheme=INTERNAL_MANAGED --protocol=HTTP \
  --health-checks=green-health-check \
  --health-checks-region=`cat ~/region` \
  --region=`cat ~/region`
gcloud compute backend-services add-backend green-service \
  --region=`cat ~/region` \
  --instance-group=instance-group-2 \
  --instance-group-zone=`cat ~/zone2` \
  --balancing-mode=UTILIZATION
gcloud compute backend-services list --format="table(name,region.basename(),protocol,loadBalancingScheme)"
```

You should see two rows: `blue-service` and `green-service`.

Routing rules (70% blue, 30% green, default to blue). This writes the YAML with placeholders, then fills in your project and region:

```bash
cat > ~/urlmap.yaml <<'EOF'
name: my-ilb
defaultService: https://www.googleapis.com/compute/v1/projects/PROJECT_X/regions/REGION_X/backendServices/blue-service
hostRules:
- hosts:
  - '*'
  pathMatcher: matcher1
pathMatchers:
- name: matcher1
  defaultService: https://www.googleapis.com/compute/v1/projects/PROJECT_X/regions/REGION_X/backendServices/blue-service
  routeRules:
  - priority: 0
    matchRules:
    - prefixMatch: /
    routeAction:
      weightedBackendServices:
      - backendService: https://www.googleapis.com/compute/v1/projects/PROJECT_X/regions/REGION_X/backendServices/blue-service
        weight: 70
      - backendService: https://www.googleapis.com/compute/v1/projects/PROJECT_X/regions/REGION_X/backendServices/green-service
        weight: 30
EOF
sed -i "s|PROJECT_X|`cat ~/project`|g; s|REGION_X|`cat ~/region`|g" ~/urlmap.yaml
grep -c "_X" ~/urlmap.yaml; grep backendServices ~/urlmap.yaml
```

The first line printed must be `0` (no placeholders left). The four lines after it should show your real project ID and region.

```bash
gcloud compute url-maps import my-ilb \
  --source ~/urlmap.yaml \
  --region=`cat ~/region` --quiet
gcloud compute url-maps list --format="table(name,region.basename(),defaultService.basename())"
```

You should see `my-ilb` with default service `blue-service`.

Frontend (proxy plus forwarding rule on 10.10.30.5 in subnet-b):

```bash
gcloud compute target-http-proxies create my-ilb-target-proxy \
  --url-map=my-ilb \
  --url-map-region=`cat ~/region` \
  --region=`cat ~/region`
gcloud compute forwarding-rules create my-ilb-forwarding-rule \
  --load-balancing-scheme=INTERNAL_MANAGED \
  --network=my-internal-app \
  --subnet=subnet-b \
  --address=10.10.30.5 \
  --ports=80 \
  --region=`cat ~/region` \
  --target-http-proxy=my-ilb-target-proxy \
  --target-http-proxy-region=`cat ~/region`
gcloud compute forwarding-rules list --format="table(name,region.basename(),IPAddress,loadBalancingScheme)"
```

You should see `my-ilb-forwarding-rule` with IP `10.10.30.5`, `INTERNAL_MANAGED`.

Check my progress: Configure the load balancer.

If the checkpoint stays red after two or three tries a minute apart, open Network Services > Load balancing in the Console and confirm `my-ilb` is listed with two backend services.

## Task 3. Test the load balancer

Wait 3 to 5 minutes after the frontend block. First confirm both backends are healthy:

```bash
gcloud compute backend-services get-health blue-service --region=`cat ~/region` | grep healthState
gcloud compute backend-services get-health green-service --region=`cat ~/region` | grep healthState
```

You should see `healthState: HEALTHY` twice. If you see `UNHEALTHY` or nothing, wait a minute and run it again.

Send 20 requests through the load balancer and count which backend answered:

```bash
gcloud compute ssh utility-vm --zone=`cat ~/zone1` --tunnel-through-iap --quiet \
  --command="for i in 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20; do curl -s 10.10.30.5 | grep -o 'instance-group-[12]'; done | sort | uniq -c"
```

You should see two lines, roughly 14 for `instance-group-1` (blue) and 6 for `instance-group-2` (green). The exact numbers vary run to run. No output at all means the load balancer is not ready yet: wait two minutes and repeat.

Task 3 has no checkpoint.

## Quiz answer

Which of these fields identifies the location of the backend?

Answer: "Server Location" (third option, the last one).
