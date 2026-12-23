# Deployment evidence

[Back to AWS Time Service](../README.md) · [Network](#network-and-traffic) · [Recovery](#instance-replacement) · [Troubleshooting](#health-check-failures)

I used two different checks to answer two different questions. Could the load balancer reach targets in both zones? Would Auto Scaling replace a terminated instance?

## Network and traffic

The original address was `time.joshcloudlab.com`. The environment has since been removed.

| Component | Configuration | Console capture |
| --- | --- | --- |
| VPC | `10.0.0.0/16` in Ohio, with public subnets `10.0.1.0/24` in `us-east-2a` and `10.0.2.0/24` in `us-east-2b` | [Resource map](screenshots/vpc-architecture.png) |
| Shared route table | Both subnets used the internet gateway for `0.0.0.0/0` | [Routes](screenshots/public-route-table.png) |
| Route 53 | An A alias resolved the site name to the load balancer | [Alias record](screenshots/route53-alias.png) |
| Application Load Balancer | One HTTP listener on port 80 forwarded traffic to the instance target group | [Listener](screenshots/load-balancer.png) |
| EC2 | The Flask application ran on instances in two zones | [Instances](screenshots/multi-az-instances.png) |
| Launch template | The group used a repeatable Amazon Linux 2023 configuration and an EC2 instance role | [Template](screenshots/launch-template.png) |

### Two healthy targets

I checked that both registered instances passed the HTTP health check. The target group showed one healthy target in each Availability Zone.

![Two healthy targets on port 80, one in each Ohio Availability Zone](screenshots/target-group-two-healthy.png)

## Instance replacement

The [Auto Scaling group settings](screenshots/auto-scaling-group.png) show a desired capacity of one. The two-target capture above records a separate configuration.

1. I manually terminated one running instance.
2. Auto Scaling detected the loss and launched a replacement. The newest activity entries show both actions.
3. I matched the replacement in the activity history with the [healthy target on port 80](screenshots/target-group-health.png).

![Auto Scaling activity showing a termination and a successful replacement launch](screenshots/asg-self-healing-test.png)

I could reach the site during my manual checks. Those spot checks don’t establish continuous uptime or measure recovery time.

## Health check failures

During setup, EC2 reported that its system checks passed, but the load balancer marked the application targets unhealthy. With load balancer health checks enabled for the group, Auto Scaling kept replacing instances using the same launch configuration.

I traced the problem to the launch template’s network configuration and created a corrected version. I verified that the targets passed their HTTP checks and that repeated replacements stopped.

The distinction mattered when troubleshooting. EC2 could report a healthy machine while the load balancer still couldn’t reach the application.

## Application output

The app reads the current UTC time once and converts it to `America/New_York`. In this example, the same instant falls on November 3 in UTC and November 2 in Eastern time.

![The Flask page shows 01:17:03 AM UTC and 08:17:03 PM EST on the previous date](screenshots/live-app.png)

[Application source](../app.py) · [HTML template](../templates/index.html) · [AWS architecture icons](https://aws.amazon.com/architecture/icons/)
