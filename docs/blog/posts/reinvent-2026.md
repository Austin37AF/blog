---
date: 2026-12-04
authors: [austin]
categories:
  - Conferences
  - AWS
tags:
  - reinvent
  - kubecon
  - open-source-summit
---

# re:Invent 2026: How It Stacks Up Against KubeCon and Open Source Summit

I just got back from AWS re:Invent 2026 in Las Vegas. It was my first time attending, so I
had no idea what to expect. Overall it was a good event, but it works very differently
from the conferences I'm used to, KubeCon (Salt Lake City, 2024) and Open Source Summit
(Denver, 2025), and that difference shaped my whole week.

!!! abstract "TL;DR"
    - **re:Invent:** best for networking with AWS account teams and colleagues and catching
      up on AWS launches. Plan around 30-minute walks and long queues.
    - **KubeCon:** best for deep, technical cloud native talks, back to back under one roof.
    - **Open Source Summit:** smaller and more intimate, and the OpenSSF security track is
      a highlight.

<!-- more -->

## Getting there

I registered early bird and picked the **Paris** as my hotel. It wasn't a bad choice: it
has easy access to the monorail, which runs between the MGM and the Venetian, and those
connect to the rest of the event venues.

I flew in on Sunday and picked up my badge **at the airport**. It's a great feature: you
land, grab your badge, and go straight to the hotel with registration already done.

## Getting around: the strip is bigger than it looks

On Monday, the first day of sessions, I badly underestimated how long it takes to get
around the strip and missed my first session of the day: *Deep dive into networking
architectures for Amazon EKS Hybrid Nodes* (CON410-R), an 8:30 AM chalk talk at Caesars
Palace. It was a level 400 talk on hybrid pod networking, Cilium BGP integration with
on-premises infrastructure, and the new EKS Hybrid Nodes gateway, exactly the kind of deep
Kubernetes content I came for.

re:Invent isn't one building. It's spread across several event centers up and down the
strip. Some things I learned the hard way:

- **Budget about 30 minutes** to get from one event center to another.
- **Queues start 30–60 minutes before a session** if you don't have a reserved seat, and
  they fill up fast.
- So in practice you can do about **one session every other hour**, not back to back.

After Monday I changed my approach: keep sessions in the same event center, or at least in
venues close to each other. Wynn/Encore and Caesars Forum, for example, are about 20–25
minutes apart, which is manageable going back and forth.

### Reservations and queues

This may just come with the size of the event and the number of attendees, but the seat
reservation and queuing system was poorly executed. The session rooms are small, so only a
few people get reservations. Everyone else stands in a queue for 30 to 60 minutes to
*maybe* get a seat.

KubeCon and Open Source Summit handle this much better. Both make sure every room has more
than enough space for a big crowd, so you can just walk in.

!!! tip "If it's your first re:Invent"
    Plan your day by venue first and topic second. Stick to one event center or a pair of
    nearby ones (like Wynn/Encore and Caesars Forum), and reserve seats for the sessions you
    really care about.

## Food

The food was excellent. Each event center served something different every day, so
it never got repetitive.

## Highlights

### Announcements that matter to me

Only one re:Invent announcement really stood out to me, and it was AWESOME:
**[Amazon Ergo](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)**,
Amazon's new **open weight** foundation model for software engineering and agentic AI
workflows. It's available on Amazon Bedrock, and you can fine-tune it with your own data on
SageMaker AI. Because the weights are open, you can also self-host it, the same way people
run Kimi or Qwen. An open weight model from AWS is a game changer.

The other launch I was excited about actually came a few weeks earlier, at KubeCon:
**[AWS Nitro Sandboxes for Amazon EKS](https://aws.amazon.com/blogs/containers/aws-nitro-sandboxes-hardware-enforced-workload-isolation-on-amazon-eks/)**.
Nitro Sandboxes give each pod its own hardware-enforced VM boundary, built on the Nitro
System. On EKS Auto Mode it's a one-line change to the pod spec. It came up again in the EKS
security chalk talk below.

### My Monday sessions

Here's what my first day (Monday, November 30) looked like. Notice the pacing: roughly one
session every 90 minutes to two hours, and a move from the Wynn/Encore to Caesars Forum
partway through the day.

| Time (PST) | Session | ID | Type | Level | Venue |
|---|---|---|---|---|---|
| ~~08:30~~ | ~~Deep dive into networking architectures for Amazon EKS Hybrid Nodes~~ (missed) | CON410-R | Chalk talk | 400 | Caesars Palace, Trevi |
| 10:00 | Dealing with Terraform/IaC/Compliance in AI-era | COM354 | Meetup | 300 | Wynn/Encore, Cristal 2 |
| 11:30 | AWS infrastructure as code: A year in review | DVT202 | Breakout | 200 | Caesars Forum, Forum 120 |
| 13:00 | Layered security for Amazon EKS: Patterns that scale | CON305-R | Chalk talk | 300 | Caesars Forum, Academy 409 |
| 14:30 | Reduce LLM inference costs up to 80% through caching with Valkey | OPN405-R | Chalk talk | 400 | Caesars Forum, Academy 417 |
| 16:30 | The future of Kubernetes on AWS | CON201 | Breakout | 200 | Caesars Forum, Forum 120 |

**Dealing with Terraform/IaC/Compliance in AI-era (COM354).** A community meetup on how
Terraform work changes when you mix AI into day-to-day DevOps/SRE tasks. It wasn't recorded,
which is a shame, because it was a good discussion about the tools and methods you can use to
keep infrastructure as code secure when much of it is now AI-generated. The question has
shifted from "how do I write this module?" to "how do I trust the module an agent just wrote
for me?" What I wrote down:

- **[Anton Babenko](https://antonbabenko.com/)** and his
  **[Terraform Weekly](https://weekly.tf/)** newsletter, a weekly roundup of the Terraform
  ecosystem.
- **[terraform-skill](https://github.com/antonbabenko/terraform-skill)**, an agent skill for
  Terraform and OpenTofu best practices: testing, module structure, CI/CD, and security
  scanning with tools like Trivy and Checkov.
- **[modules.tf](https://modules.tf/)**, agent skills plus a deterministic CLI that
  [review Terraform module pull requests](https://antonbabenko.com/modules-tf-now-reviews-terraform-module-pull-requests/)
  against written rules and list every check they couldn't run.
- **Negative testing:** prove that things your specifications, compliance, and security
  requirements forbid *can't* be created, instead of only testing that the intended resources
  can.
- **[Agent Toolkit for AWS](https://github.com/aws/agent-toolkit-for-aws)**, AWS's official
  MCP servers, skills, and plugins for AI agents that build on AWS.
- **[Deliberation](https://usedeliberation.com/)**, an MCP server and agent plugin that has
  several models review the same plan independently and reports one verdict, keeping the
  disagreements visible.

**AWS infrastructure as code: A year in review (DVT202).** What's new in CloudFormation and
the CDK, plus Macquarie Group on validating CloudFormation against policy guardrails and
using an AI risk agent to speed up security review. Honestly, this one was filler: the talk I
actually wanted to see at 11:30 had no space left, so I sat in on this one instead. It's a
good example of how re:Invent's small rooms can end up choosing your schedule for you.

**Layered security for Amazon EKS (CON305-R).** A chalk talk on defense in depth for EKS,
for both EKS Auto Mode and self-managed clusters. This may have been the best talk of the
conference, and the exception to my complaint about technical depth: it walked through every
layer with concrete AWS and open source tools, from access entries to Kyverno to Nitro
sandboxes. Security is my favorite topic, so this was right in my wheelhouse. The core
message: no single control is enough. Layers compound and shrink the blast radius, and EKS
already hardens the control plane for you, so the rest of the stack is up to you. My notes,
layer by layer:

- **Cluster access.** Use access entries for human and CI/CD access, mapped to cluster
  RBAC. Access entries replace the old `aws-auth` ConfigMap. Have a break-glass path ready
  for firefighting.
- **Workload access.** Use EKS Pod Identity with IAM roles: one pod, one role, minimal
  permissions.
- **Software supply chain: build, scan, sign.** Scan images with Amazon Inspector, sign them
  with AWS Signer, use ECR pull-through cache and lifecycle policies, and pin images by
  digest (SHA). An admission controller like Kyverno can enforce that only signed images
  run.
- **Network.** By default the Kubernetes network is flat, so everything can talk to
  everything. Network policies, supported natively by the VPC CNI, lock down east-west
  traffic per namespace. Best practice is default deny with explicit allows, plus admin-level
  policies for cluster-wide agents like CrowdStrike sensors.
- **Secrets.** Kubernetes Secrets aren't secure by default: anyone with read access can get
  the value. The Secrets Store CSI driver with AWS Secrets Manager mounts secrets straight
  into a pod volume instead. External Secrets is another option.
- **Policy and runtime.** Pod Security Standards and Pod Security Admission (PSS/PSA),
  ValidatingAdmissionPolicy and MutatingAdmissionPolicy (VAP/MAP), policy as code with
  Kyverno, and runtime threat detection.
- **Multi-tenancy, from soft to hard isolation:**
    1. Namespaces (soft isolation)
    2. Dedicated node pools or node groups
    3. Sandboxes (micro VMs), which slice instances into small, fully isolated pieces where
       each pod gets its own micro VM
    4. Dedicated clusters (hard isolation)

    Standard EKS provides scripts for Nitro sandboxes. Otherwise, Auto Mode is the easy path.
- **Auto Mode vs. standard mode.** Auto Mode can cut down on security patching, a bit like
  GKE's auto-update systems. The drawback is workloads that need elevated access.

**Reduce LLM inference costs up to 80% with Valkey (OPN405-R).** How KV caching reuses
intermediate states across prompts, with Valkey as the datastore, LMCache for KV reuse, and
llm-d for cache-aware routing. I'm a huge fan of Valkey, so this one was personally
interesting. I learned a lot about how LLM inference works on the memory side: GPU memory is
the bottleneck, and instead of recomputing the same intermediate state for every prompt, you
can offload the KV cache to Valkey as an L2 tier alongside NVMe. It was cool to see a project
I already love show up in the middle of the AI infrastructure stack.

**The future of Kubernetes on AWS (CON201).** EKS product leadership on where EKS is going,
including building and orchestrating agents on Kubernetes, in the cloud, on premises, and at
the edge. Let's be honest: this one felt like an AI vibe chat. With a title like "The future
of Kubernetes on AWS", I expected more about Kubernetes itself and less about agents, and I
didn't get anything out of it.

### My Tuesday sessions

Tuesday (December 1) started with the CEO keynote at the Venetian, then back to the
Wynn/Encore and Caesars Forum.

| Time (PST) | Session | ID | Type | Level | Venue |
|---|---|---|---|---|---|
| 08:30 | CEO Keynote with Matt Garman | KEY002 | Keynote | – | Venetian, Ballroom E |
| 12:00 | Machines on-call for humans: how enterprises are transforming reliability with AI SRE (sponsored by ResolveAI) | AIM234-S | Breakout (sponsored) | 200 | Wynn/Encore, Cristal 2 |
| 13:00 | Best Practices for Successful Multiplayer Game Launches | IND316-R | Chalk talk | 300 | Caesars Forum, Academy 409 |
| 16:30 | Automate AI governance and risk management with John Deere | AIM391-SC2 | Breakout (simulcast) | – | Caesars Forum, Forum 120 |

**CEO Keynote (KEY002).** Matt Garman's 135-minute keynote on AWS in the agentic era: AI
infrastructure and inference, data, agent platforms, and the agents AWS is building itself,
with customer stories and new announcements. The keynote is re:Invent's big set piece, and
it's clear there's a lot of cool stuff in development at AWS. For me, though, the
announcement with the biggest impact was Amazon Ergo, covered above. The full keynote is
[on YouTube](https://www.youtube.com/watch?v=Q4zmoZfJdEs).

**AI SRE (AIM234-S).** A ResolveAI-sponsored session with engineering leaders from SAP and
Cisco on trusting an AI SRE with every alert and ticket, not just the ones that reach a
person, and how a pilot turned into an AI-led reliability program. This was another one that
felt AI vibey: lots of big ideas about agents owning reliability, and not much I could take
home and use. Unfortunate, but with "Machines on-call for humans" in the title, I should have
known.

**Multiplayer game launches (IND316-R).** Architecture guidance and lessons learned from AWS
helping hundreds of studios, from indie to AAA, launch multiplayer games at scale. I went in
as filler, and it turned out to be one of the most interesting talks of the day. A game
launch is a great stress test for infrastructure: a huge wave of players on day one, and you
only get one shot at it. There were some really cool architecture patterns for game launches
and the infrastructure behind them.

**AI governance with John Deere (AIM391-SC2).** AWS Responsible AI practices across the AI
development lifecycle, and how John Deere automated AI risk management with AI Risk
Intelligence (AIRI): static checks at the code and documentation level, dynamic checks on
APIs and traces, and over 30% less time spent on assessments. Super cool talk! It was really
informative about the trials and tribulations manufacturing companies go through with AI,
and after a couple of AI vibe talks, it was refreshing to hear about governing AI in practice
with real numbers behind it.

### My Wednesday sessions

Wednesday (December 2) started at the MGM Grand, then moved to Caesars Forum and Caesars
Palace.

| Time (PST) | Session | ID | Type | Level | Venue |
|---|---|---|---|---|---|
| 10:00 | Extend Amazon EKS clusters for on-premises and edge use cases | HMC404 | Chalk talk | 400 | MGM Grand, Premier 320 |
| 12:00 | Allocate shared AWS infrastructure costs to your business units | COP365-R | Chalk talk | 300 | Caesars Forum, Academy 414 |
| 15:00 | Better, faster, cheaper: How Valkey is revolutionizing caching | DAT427 | Breakout | 400 | Caesars Forum, Forum 120 |
| 16:00 | Amazon EKS: Infrastructure as code, GitOps, or CI/CD | CON402-R1 | Chalk talk | 400 | Caesars Palace, Octavius 11 |

**EKS for on-premises and edge (HMC404).** Running EKS across AWS Regions, Local Zones, and
Outposts with one consistent experience and a unified control plane, for low latency and data
residency, with design patterns that follow the Well-Architected Framework. A really cool
talk, especially the Outposts content, and it made up a little for missing Monday's EKS
Hybrid Nodes chalk talk, since both are about running EKS outside an AWS Region. I walked out
with a list of research questions to dig into.

**Shared cost allocation (COP365-R).** Attributing shared S3, EKS, and network costs to the
business units that drive them, using Split Cost Allocation Data, Flexible Cost Allocation,
Cost Categories, and Data Exports for showback and chargeback. This was insightful too.
Shared clusters are notoriously hard to bill fairly, so being able to split costs down to the
pod and namespace level is really neat.

**Valkey caching (DAT427).** What's new in open source Valkey and ElastiCache: full-text and
hybrid search, a memory-efficient B-tree that can double leaderboard performance, a new
replication design that cuts replication memory overhead by up to 50%, and how ElastiCache
patches its fleet while serving workloads like Prime Day's trillion requests per minute.
This one was amazing! Together with Monday's KV caching chalk talk, it made this a great week
to be a Valkey fan. The team is doing really impressive work, and this was another genuinely
deep technical talk, the kind I'd expect at KubeCon or Open Source Summit. Leave it to Valkey
to ship a badass update.

**EKS deployment strategies (CON402-R1).** CI/CD pipelines, IaC with Terraform and the CDK,
and GitOps with Argo CD on EKS, plus the fully managed EKS Capabilities, and how to pick and
combine them based on team structure and skills. Some neat deployment strategies here, and a
quality talk on these topics overall. Instead of crowning a winner, it showed how IaC,
CI/CD, and GitOps complement each other, which paired nicely with Monday's Terraform
meetup.

### My Thursday sessions

Thursday (December 3) was two security breakouts, at the Wynn/Encore and Caesars Forum. It
was a pretty slow day for talks: it was the last day, and everything was winding down.

| Time (PST) | Session | ID | Type | Level | Venue |
|---|---|---|---|---|---|
| 13:00 | Next-gen threat detection: GuardDuty advanced security capabilities | SEC501 | Breakout | 500 | Wynn/Encore, Cristal 2 |
| 16:00 | Amazon S3 security and access control best practices | STG413 | Breakout | 400 | Caesars Forum, Forum 120 |

**GuardDuty threat detection (SEC501).** The lead scientist behind GuardDuty's detection
engine on how the team builds security models at scale, using distillation and reinforcement
learning to keep detection cost-efficient and telling normal from anomalous behavior without
training on customer data. I picked this one because Monday's EKS security chalk talk
(CON305-R) had runtime threat detection as one of its layers, and I left curious about
GuardDuty. This was exactly the follow-up I wanted: a level 500 talk, the highest level at
re:Invent, from the people who build the detection engine, explaining how the models actually
work rather than how to click through the console.

**S3 security (STG413).** A layered security framework for S3: perimeter controls against
public exposure, identity and attribute-based access across accounts, encryption options for
compliance, and monitoring that keeps validating your posture. Another filler talk, but a
solid one. The layered approach echoed Monday's EKS security talk, and there were interesting
things here for S3 that I expect to put to use at some point.

### The hallway track

Some of the best parts of the week happened outside the session rooms.

**Datadog.** After an infrastructure monitoring demo I had a great chat with one of the
Datadog folks, who walked me all around the UI. Drilling down into the logs can take you
straight to a stack trace and pull up metrics, all from the log view. Because it correlates
that data, you get the full picture of what's happening without jumping between tools.

**Dinner with our AWS account team.** On Monday evening OpenAI hosted a dinner with our
AWS account reps. I met our new AWS account Solutions Architect, a great guy. We talked
through some of our pain points and he pointed us at solutions to look into. Both the
Datadog chat and the SA conversation were fantastic, and we have follow-ups planned.

**Colleagues.** I met a lot of colleagues I normally wouldn't work with. Getting to network
with them, see what each team is doing, and compare their practices with ours was an awesome
experience.

### The expo hall

The expo hall was great. The catch: I spent so much time walking between venues that it was
hard to find time to hang out there and talk with vendors.

### The parties

The parties were less sales-pitchy than I expected.

- **Tuesday:** Topgolf with Datadog, where I met our Datadog account manager. He's fantastic
  and always available to help. After that we went to Brooklyn Bowl for Datadog's big event,
  with Billie Joe Armstrong playing live covers. A really awesome night.
- **Wednesday:** A team dinner with some colleagues, then an event with the AWS account
  team. It was another chance to meet colleagues I hadn't crossed paths with earlier in the
  week, and we got free cowboy hats. Later was Omnia, where Nelly was playing. The place was
  packed, and I left early to rest up for the next day of talks.
- **Thursday:** re:Play, AWS's big show at Allegiant Stadium, with Calvin Harris. Lots of
  fun, and another night hanging out with the AWS account team and colleagues.

These were fantastic events, but the highlight of every one of them was the time with
colleagues.

## Comparing the three

| | re:Invent 2026 (Las Vegas) | KubeCon + CloudNativeCon NA 2024 (Salt Lake City) | Open Source Summit NA 2025 (Denver) |
|---|---|---|---|
| Organizer | AWS | CNCF / Linux Foundation | Linux Foundation |
| Focus | AWS products and launches | Kubernetes and cloud native projects | Linux and open source broadly |
| Venue layout | Several event centers across the Las Vegas strip | One convention center | One convention center |
| Time between sessions | ~30 min between venues, plus a 30–60 min queue without a reservation | 5–10 min walk | 5–10 min walk |
| Room capacity | Small rooms; few reservations, long standby queues | Rooms sized for large crowds | Rooms sized for large crowds |
| Realistic pace | One session every other hour | Back-to-back sessions | Back-to-back sessions |
| Technical depth | Mostly AWS tooling; usually higher-level | Deep, in-the-weeds talks | Deep, in-the-weeds talks |
| Expo hall | Salesy but still great; hard to fit in around the travel between venues | Salesy but still great | Small and not very salesy; not really the focus |
| Community vibe | Great | Great | Great |
| Best for | Networking with AWS account teams and colleagues; catching up on new AWS releases and tooling | Deep, technical cloud native discussions | A smaller, more intimate event with close access to speakers and the Linux Foundation; security talks at the OpenSSF event |

### Logistics: one building vs. a whole city strip

This was the biggest difference for me. KubeCon and Open Source Summit are each held in a
single event center, so getting between sessions takes 5–10 minutes. I could book sessions
back to back and pick talks purely on content. At re:Invent, location matters as much as the
topic. You plan around travel time and queues, and you get through fewer sessions per day.

### Vendor event vs. community events

Vendors are obviously very salesy while you're there, but that's just as true at KubeCon,
and both expo halls were still great. Open Source Summit was the exception: its expo hall was
small, not very salesy, and not really the focus of the event. The community vibe was great at re:Invent too; nothing stood out as
different.

### Technical depth

This is an AWS conference, so it's no surprise that most discussions are about AWS tooling.
Even so, most of the talks I watched didn't get as deep into the weeds as a typical talk at
KubeCon or Open Source Summit. The big exceptions were the EKS layered security chalk talk
(CON305-R) and the Valkey caching breakout (DAT427).

## Would I go again?

Absolutely, if what I want is time to network with AWS account reps and colleagues while
picking up new AWS releases and tooling. re:Invent is great for that.

If I'm after much more technical cloud native discussions, though, I'd pick KubeCon.

Open Source Summit has its own appeal. It's a much smaller event than the other two, which
makes it far more intimate: you get closer to the speakers and the Linux Foundation folks.
It also ended with the OpenSSF event, which was entirely security talks. Security is my
favorite topic, so that alone makes it worth the trip.
