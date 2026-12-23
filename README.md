# AWS Time Service

I built a small Flask app that displays UTC and U.S. Eastern time. I deployed it on EC2 to test how a load balancer routes requests and how Auto Scaling recovers when an instance disappears.

**Status** · Deployed and tested in Ohio (`us-east-2`). I took the environment down after testing to avoid ongoing charges.

[Deployment evidence](docs/validation.md) · [Run locally](#run-locally) · [AWS Architecture Labs](https://github.com/JoshfBenros/aws-architecture-labs)

## Request path

![Route 53 resolves the site name. An internet-facing Application Load Balancer forwards HTTP requests to EC2 targets in two public subnets.](docs/diagrams/01-request-path.png)

Both subnets were public. I limited direct access to the app by allowing inbound HTTP on the instances only from the load balancer’s security group. The lab used HTTP on port 80 throughout.

[Network configuration](docs/validation.md#network-and-traffic) · [Editable diagram](docs/diagrams/01-request-path.drawio)

## Instance replacement

I terminated a running EC2 instance and followed its replacement through the Auto Scaling activity history. I then checked the target group to confirm that the new instance could serve requests.

![Auto Scaling launches a replacement from the launch template. The load balancer checks the new target before routing requests to it.](docs/diagrams/02-instance-replacement.png)

**What I learned** · During setup, EC2 system checks passed while the load balancer’s HTTP checks failed. Auto Scaling kept replacing instances until I corrected the network settings in the launch template.

[Recovery test and troubleshooting](docs/validation.md#instance-replacement) · [Editable diagram](docs/diagrams/02-instance-replacement.drawio)

## Run locally

From the repository root with Python 3.9 or newer on macOS or Linux, run the following commands.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m flask --app app run
```

Open [localhost:5000](http://127.0.0.1:5000/). Refresh the page to get a new timestamp. The app runs locally without AWS credentials.

[Flask app](app.py) · [HTML template](templates/index.html) · [Dependencies](requirements.txt) · [Sample output](docs/screenshots/live-app.png)
