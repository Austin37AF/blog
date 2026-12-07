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

I just got back from my first AWS re:Invent, and I honestly didn't know what to expect. It
turned out to be a good week, but it runs very differently from the conferences I'm used to:
KubeCon (Salt Lake City, 2024) and Open Source Summit (Denver, 2025). That difference shaped
almost everything about how I spent my time.

!!! abstract "TL;DR"
    - **re:Invent:** best for networking with AWS account teams and colleagues, and for
      catching up on AWS launches. Plan around 30-minute walks and long queues.
    - **KubeCon:** best for deep, technical cloud native talks, back to back under one roof.
    - **Open Source Summit:** smaller and more intimate, with the OpenSSF security track as
      a highlight.

<!-- more -->

## Getting there

I registered early bird and booked the **Paris**, which turned out to be a solid choice. It's
right by the monorail, which runs between the MGM Grand and the Venetian, and from there you
can reach the rest of the event venues.

I flew in on Sunday and picked up my badge **right at the airport**, which is a great touch.
You land, grab your badge, and head to your hotel with registration already out of the way.

Swag pickup came with a live DJ, and this is exactly how I felt walking through it:

![Dancing in a dimly lit club](images/reinvent-2026/swag-pickup.gif){ loading=lazy }

## Getting around: the Strip is bigger than it looks

Monday was the first day of sessions, and I learned my first lesson before 9 AM. I badly
underestimated how long it takes to get around the Strip and missed my first session:
*Deep dive into networking architectures for Amazon EKS Hybrid Nodes* (CON410-R), an 8:30 AM
chalk talk at Caesars Palace. It was a level 400 talk on hybrid pod networking, Cilium BGP
integration with on-premises networks, and the new EKS Hybrid Nodes gateway, exactly the kind
of deep Kubernetes content I came for.

The problem is that re:Invent isn't one building. It's spread across several event centers
up and down the Strip, and that changes the math on every session:

- **Budget about 30 minutes** to get from one event center to another.
- **Queues start 30–60 minutes before a session** if you don't have a reserved seat, and
  they fill up fast.
- Put together, that's realistically **one session every other hour**, not back to back.

After Monday, I started grouping my sessions by venue, keeping them in the same event center
or in ones close to each other. Wynn/Encore and Caesars Forum, for example, are about 20–25
minutes apart, which is easy enough to go back and forth.

### Reservations and queues

Some of this probably just comes with the size of the event, but the seat reservation and
queuing system was the weakest part of the week. The session rooms are small, so only a
handful of people get reservations. Everyone else stands in line for 30 to 60 minutes to
*maybe* get a seat.

KubeCon and Open Source Summit handle this much better. Their rooms are sized for big
crowds, so you can usually just walk in.

!!! tip "If it's your first re:Invent"
    Plan your day by venue first and topic second. Stick to one event center or a pair of
    nearby ones (like Wynn/Encore and Caesars Forum), and reserve seats for the sessions you
    care about most.

## Food

The food was excellent. Each event center served something different every day, so it never
got repetitive.

## Highlights

### Announcements that matter to me

Only one re:Invent announcement really stood out to me, and it was awesome:
**[Amazon Ergo](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)**,
Amazon's new **open weight** foundation model for software engineering and agentic AI
workflows. You can use it on Amazon Bedrock or fine-tune it with your own data on SageMaker
AI, and because the weights are open, you can self-host it the same way people run Kimi or
Qwen. An open weight model from AWS is a game changer.

The other launch I was excited about actually came a few weeks earlier, at KubeCon:
**[AWS Nitro Sandboxes for Amazon EKS](https://aws.amazon.com/blogs/containers/aws-nitro-sandboxes-hardware-enforced-workload-isolation-on-amazon-eks/)**.
Nitro Sandboxes give each pod its own hardware-enforced VM boundary, built on the Nitro
System, and on EKS Auto Mode it's a one-line change to the pod spec. It came up again in the
EKS security chalk talk below.

### My Monday sessions

Here's what my first day (Monday, November 30) looked like. Notice the pacing: about one
session every 90 minutes to two hours, with a move from Wynn/Encore to Caesars Forum partway
through the day.

| Time (PST) | Session | ID | Type | Level | Venue |
|---|---|---|---|---|---|
| ~~08:30~~ | ~~Deep dive into networking architectures for Amazon EKS Hybrid Nodes~~ (missed) | CON410-R | Chalk talk | 400 | Caesars Palace, Trevi |
| 10:00 | Dealing with Terraform/IaC/Compliance in AI-era | COM354 | Meetup | 300 | Wynn/Encore, Cristal 2 |
| 11:30 | AWS infrastructure as code: A year in review | DVT202 | Breakout | 200 | Caesars Forum, Forum 120 |
| 13:00 | Layered security for Amazon EKS: Patterns that scale | CON305-R | Chalk talk | 300 | Caesars Forum, Academy 409 |
| 14:30 | Reduce LLM inference costs up to 80% through caching with Valkey | OPN405-R | Chalk talk | 400 | Caesars Forum, Academy 417 |
| 16:30 | The future of Kubernetes on AWS | CON201 | Breakout | 200 | Caesars Forum, Forum 120 |

**Dealing with Terraform/IaC/Compliance in AI-era (COM354).** This community meetup was about
how Terraform work changes once AI is part of your day-to-day DevOps and SRE tasks. It wasn't
recorded, which is a shame, because it was a really good discussion about keeping
infrastructure as code secure when so much of it is AI-generated. The question is shifting
from "how do I write this module?" to "how do I trust the module an agent just wrote?" Here's
what I wrote down:

- **[Anton Babenko](https://antonbabenko.com/)** and his
  **[Terraform Weekly](https://weekly.tf/)** newsletter, a weekly roundup of what's happening
  in the Terraform ecosystem.
- **[terraform-skill](https://github.com/antonbabenko/terraform-skill)**, an agent skill that
  teaches Terraform and OpenTofu best practices: testing, module structure, CI/CD, and
  security scanning with tools like Trivy and Checkov.
- **[modules.tf](https://modules.tf/)**, which pairs agent skills with a deterministic CLI to
  [review Terraform module pull requests](https://antonbabenko.com/modules-tf-now-reviews-terraform-module-pull-requests/)
  against written rules, and lists every check it couldn't run.
- **Negative testing:** don't just test that the resources you want can be created. Prove
  that the things your specs, compliance, and security requirements forbid *can't* be.
- **[Agent Toolkit for AWS](https://github.com/aws/agent-toolkit-for-aws)**, AWS's official
  set of MCP servers, skills, and plugins for AI agents that build on AWS.
- **[Deliberation](https://usedeliberation.com/)**, an MCP server and agent plugin that has
  several models review the same plan independently, then reports a single verdict while
  keeping their disagreements visible.

**AWS infrastructure as code: A year in review (DVT202).** A recap of what's new in
CloudFormation and the CDK, plus Macquarie Group on validating CloudFormation against policy
guardrails and using an AI risk agent to speed up security reviews. To be honest, this one
was filler. The talk I actually wanted at 11:30 was full, so I sat in on this instead. It's a
good example of how re:Invent's small rooms can end up choosing your schedule for you.

**Layered security for Amazon EKS (CON305-R).** This chalk talk on defense in depth for EKS,
covering both Auto Mode and self-managed clusters, may have been the best talk of the
conference. It was also the exception to my complaint about technical depth: it walked
through every layer with concrete AWS and open source tools, from access entries to Kyverno
to Nitro sandboxes. Security is my favorite topic, so this was right in my wheelhouse. The
core message was that no single control is enough. Layers compound and shrink the blast
radius, and while EKS hardens the control plane for you, the rest of the stack is up to you.
My notes, layer by layer:

- **Cluster access.** Use access entries, which replace the old `aws-auth` ConfigMap, to map
  human and CI/CD access to cluster RBAC. Keep a break-glass path ready for when you need to
  firefight.
- **Workload access.** Use EKS Pod Identity with IAM roles: one pod, one role, minimal
  permissions.
- **Software supply chain: build, scan, sign.** Scan images with Amazon Inspector, sign them
  with AWS Signer, use ECR pull-through cache and lifecycle policies, and pin images by
  digest (SHA). An admission controller like Kyverno can then make sure only signed images
  run.
- **Network.** Out of the box, the Kubernetes network is flat: everything can talk to
  everything. Network policies, supported natively by the VPC CNI, lock down east-west
  traffic per namespace. The best practice is default deny with explicit allows, plus
  admin-level policies for cluster-wide agents like CrowdStrike sensors.
- **Secrets.** Kubernetes Secrets aren't secure by default, since anyone with read access can
  get the value. The Secrets Store CSI driver with AWS Secrets Manager mounts secrets straight
  into a pod volume instead, and External Secrets is another option.
- **Policy and runtime.** Pod Security Standards and Pod Security Admission (PSS/PSA),
  ValidatingAdmissionPolicy and MutatingAdmissionPolicy (VAP/MAP), policy as code with
  Kyverno, and runtime threat detection.
- **Multi-tenancy, from soft to hard isolation:**
    1. Namespaces (soft isolation)
    2. Dedicated node pools or node groups
    3. Sandboxes (micro VMs), which slice an instance into small, fully isolated pieces so
       each pod gets its own micro VM
    4. Dedicated clusters (hard isolation)

    Standard EKS provides scripts for setting up Nitro sandboxes, but Auto Mode is the easy
    path.
- **Auto Mode vs. standard mode.** Auto Mode can take a lot of security patching off your
  plate, a bit like GKE's auto-update features. The tradeoff is workloads that need elevated
  access.

**Reduce LLM inference costs up to 80% with Valkey (OPN405-R).** This chalk talk covered how
KV caching reuses intermediate states across prompts, using Valkey as the datastore, LMCache
for KV reuse, and llm-d for cache-aware routing. I'm a huge Valkey fan, so this one was
personally interesting, and I learned a lot about the memory side of LLM inference. GPU
memory is the bottleneck, so instead of recomputing the same intermediate state for every
prompt, you can offload the KV cache to Valkey as an L2 tier alongside NVMe. It was cool to
see a project I already love show up in the middle of the AI infrastructure stack.

**The future of Kubernetes on AWS (CON201).** EKS product leadership talked about where EKS is
headed, including building and orchestrating agents on Kubernetes in the cloud, on premises,
and at the edge. Let's be honest: this one felt like an AI vibe chat. With a title like "The
future of Kubernetes on AWS", I expected more about Kubernetes itself and less about agents,
and I didn't get anything out of it.

### My Tuesday sessions

Tuesday (December 1) kicked off with the CEO keynote at the Venetian, then it was back to
Wynn/Encore and Caesars Forum for the rest of the day.

| Time (PST) | Session | ID | Type | Level | Venue |
|---|---|---|---|---|---|
| 08:30 | CEO Keynote with Matt Garman | KEY002 | Keynote | – | Venetian, Ballroom E |
| 12:00 | Machines on-call for humans: how enterprises are transforming reliability with AI SRE (sponsored by ResolveAI) | AIM234-S | Breakout (sponsored) | 200 | Wynn/Encore, Cristal 2 |
| 13:00 | Best Practices for Successful Multiplayer Game Launches | IND316-R | Chalk talk | 300 | Caesars Forum, Academy 409 |
| 16:30 | Automate AI governance and risk management with John Deere | AIM391-SC2 | Breakout (simulcast) | – | Caesars Forum, Forum 120 |

**CEO Keynote (KEY002).** Matt Garman's 135-minute keynote covered AWS in the agentic era: AI
infrastructure and inference, data, agent platforms, and the agents AWS is building itself,
along with customer stories and a wave of announcements. It's re:Invent's big set piece, and
it's clear AWS has a lot of cool things in development. For me, though, the announcement
with the biggest impact was Amazon Ergo, covered above. The full keynote is
[on YouTube](https://www.youtube.com/watch?v=Q4zmoZfJdEs).

**AI SRE (AIM234-S).** In this ResolveAI-sponsored session, engineering leaders from SAP and
Cisco talked about trusting an AI SRE with every alert and ticket, not just the ones that
reach a person, and how a pilot grew into an AI-led reliability program. Unfortunately, this
was another one that felt AI vibey: lots of big ideas about agents owning reliability, and not
much I could take home and use. With "Machines on-call for humans" in the title, I should
have known.

**Multiplayer game launches (IND316-R).** AWS shared architecture guidance and lessons
learned from helping hundreds of studios, from indie to AAA, launch multiplayer games at
scale. I went in as filler, and it turned out to be one of the most interesting talks of the
day. A game launch is a great stress test for infrastructure, with a huge wave of players on
day one and only one shot to get it right, and there were some really cool architecture
patterns for handling it.

**AI governance with John Deere (AIM391-SC2).** This session paired AWS Responsible AI
practices across the AI development lifecycle with how John Deere automated AI risk
management using AI Risk Intelligence (AIRI). Static checks cover the code and
documentation, dynamic checks analyze APIs and traces in real time, and together they cut
assessment time by more than 30%. Super cool talk! It was really informative about the trials
and tribulations manufacturing companies go through with AI, and after a couple of AI vibe
talks, it was refreshing to hear about governing AI in practice with real numbers behind it.

### My Wednesday sessions

Wednesday (December 2) started at the MGM Grand, then moved to Caesars Forum and Caesars
Palace.

| Time (PST) | Session | ID | Type | Level | Venue |
|---|---|---|---|---|---|
| 10:00 | Extend Amazon EKS clusters for on-premises and edge use cases | HMC404 | Chalk talk | 400 | MGM Grand, Premier 320 |
| 12:00 | Allocate shared AWS infrastructure costs to your business units | COP365-R | Chalk talk | 300 | Caesars Forum, Academy 414 |
| 15:00 | Better, faster, cheaper: How Valkey is revolutionizing caching | DAT427 | Breakout | 400 | Caesars Forum, Forum 120 |
| 16:00 | Amazon EKS: Infrastructure as code, GitOps, or CI/CD | CON402-R1 | Chalk talk | 400 | Caesars Palace, Octavius 11 |

**EKS for on-premises and edge (HMC404).** This chalk talk covered running EKS across AWS
Regions, Local Zones, and Outposts with a consistent experience and a unified control plane,
for low latency and data residency, along with design patterns that follow the
Well-Architected Framework. It was a really cool talk, especially the Outposts content, and
it made up a little for missing Monday's Hybrid Nodes chalk talk, since both are about running
EKS outside an AWS Region. I walked out with a list of questions I want to research.

**Shared cost allocation (COP365-R).** This one covered how to attribute shared S3, EKS, and
network costs to the business units that drive them, using Split Cost Allocation Data,
Flexible Cost Allocation, Cost Categories, and Data Exports for showback and chargeback. It
was insightful, too. Shared clusters are notoriously hard to bill fairly, so being able to
split costs down to the pod and namespace level is really neat.

**Valkey caching (DAT427).** A tour of what's new in open source Valkey and ElastiCache:
full-text and hybrid search, a memory-efficient B-tree that can double leaderboard
performance, a new replication design that cuts replication memory overhead by up to 50%,
and the infrastructure that lets ElastiCache patch its fleet while serving workloads like
Prime Day's trillion requests per minute. This one was amazing! Together with Monday's KV
caching chalk talk, it made this a great week to be a Valkey fan. The team is doing really
impressive work, and this was another genuinely deep technical talk, the kind I'd expect at
KubeCon or Open Source Summit. Leave it to Valkey to ship a badass update.

**EKS deployment strategies (CON402-R1).** This chalk talk compared CI/CD pipelines, IaC with
Terraform and the CDK, and GitOps with Argo CD on EKS, plus the fully managed EKS
Capabilities, and how to choose and combine them based on your team's structure and skills.
It had some neat deployment strategies and was a quality talk overall. Instead of crowning a
winner, it showed how IaC, CI/CD, and GitOps complement each other, which paired nicely with
Monday's Terraform meetup.

### My Thursday sessions

Thursday (December 3) was a slow day for talks. It was the last day and everything was
winding down, so I caught two security breakouts, at Wynn/Encore and Caesars Forum.

| Time (PST) | Session | ID | Type | Level | Venue |
|---|---|---|---|---|---|
| 13:00 | Next-gen threat detection: GuardDuty advanced security capabilities | SEC501 | Breakout | 500 | Wynn/Encore, Cristal 2 |
| 16:00 | Amazon S3 security and access control best practices | STG413 | Breakout | 400 | Caesars Forum, Forum 120 |

**GuardDuty threat detection (SEC501).** The lead scientist behind GuardDuty's detection
engine explained how the team builds security models at scale: using distillation and
reinforcement learning to keep detection cost-efficient, and telling normal behavior from
anomalous behavior without training on customer data. I picked this one because Monday's
EKS security chalk talk (CON305-R) listed runtime threat detection as one of its layers, and
I left curious about GuardDuty. This was exactly the follow-up I wanted: a level 500 talk,
the highest level at re:Invent, from the people who build the detection engine, explaining
how the models actually work rather than how to click through the console.

**S3 security (STG413).** This breakout laid out a layered security framework for S3:
perimeter controls against public exposure, identity- and attribute-based access across
accounts, encryption options for compliance, and monitoring that keeps validating your
posture. It was another filler talk, but a solid one. The layered approach echoed Monday's
EKS security talk, and there were interesting ideas here for S3 that I expect to put to use
at some point.

### The hallway track

Some of the best parts of the week happened outside the session rooms.

**Datadog.** After an infrastructure monitoring demo, I had a great chat with one of the
Datadog folks, who walked me all around the UI. From the logs, you can drill straight down to
a stack trace and pull up the related metrics. Because Datadog correlates all of that data,
you get the full picture of what's happening without jumping between tools.

**Dinner with our AWS account team.** On Monday evening, OpenAI hosted a dinner with our AWS
account reps, where I met our new AWS Solutions Architect, a great guy. We talked through
some of our pain points, and he pointed us toward solutions to look into. Both that
conversation and the Datadog chat were fantastic, and we have follow-ups planned with each.

**Colleagues.** I met a lot of colleagues I don't normally get to work with. Networking with
them, hearing what each team is working on, and comparing their practices with ours was an
awesome experience.

### The expo hall

The expo hall was great. The catch was that I spent so much time walking between venues
that it was hard to find time to hang out there and talk with vendors.

### The parties

The parties were less sales-pitchy than I expected.

- **Tuesday:** Topgolf with Datadog, where I met our Datadog account manager, who's
  fantastic and always available to help. From there we headed to Brooklyn Bowl for
  Datadog's big event, with Billie Joe Armstrong playing live covers. A really awesome night.

  ![Billie Joe Armstrong playing live at Brooklyn Bowl](images/reinvent-2026/brooklyn-bowl.jpg){ loading=lazy }

- **Wednesday:** A team dinner with some colleagues, then an event with the AWS account team
  at AREA15, which was another chance to meet colleagues I hadn't crossed paths with yet. It's
  also where we got free cowboy hats! Later we went to Omnia, where Nelly was playing. The place was packed, so
  I left early to rest up for the last day of talks.

  ![The free cowboy hat](images/reinvent-2026/cowboy-hat.jpg){ loading=lazy width="400" }
  ![AREA15 on Wednesday night](images/reinvent-2026/area15.jpg){ loading=lazy }

- **Thursday:** re:Play, AWS's big show at Allegiant Stadium, with Calvin Harris. It was a
  lot of fun, and another night hanging out with the AWS account team and colleagues.

  ![Calvin Harris at re:Play in Allegiant Stadium](images/reinvent-2026/replay-allegiant.jpg){ loading=lazy }

The headliners were great, but the people made the nights. Hanging out with my colleagues
was the best part of every one.

## Comparing the three

| | re:Invent 2026 (Las Vegas) | KubeCon + CloudNativeCon NA 2024 (Salt Lake City) | Open Source Summit NA 2025 (Denver) |
|---|---|---|---|
| Organizer | AWS | CNCF / Linux Foundation | Linux Foundation |
| Focus | AWS products and launches | Kubernetes and cloud native projects | Linux and open source broadly |
| Venue layout | Several event centers across the Las Vegas Strip | One convention center | One convention center |
| Time between sessions | ~30 min between venues, plus a 30–60 min queue without a reservation | 5–10 min walk | 5–10 min walk |
| Room capacity | Small rooms; few reservations, long standby queues | Rooms sized for large crowds | Rooms sized for large crowds |
| Realistic pace | One session every other hour | Back-to-back sessions | Back-to-back sessions |
| Technical depth | Mostly AWS tooling; usually higher-level | Deep, in-the-weeds talks | Deep, in-the-weeds talks |
| Expo hall | Salesy but still great; hard to fit in around the travel between venues | Salesy but still great | Small and not very salesy; not really the focus |
| Community vibe | Great | Great | Great |
| Best for | Networking with AWS account teams and colleagues; catching up on new AWS releases and tooling | Deep, technical cloud native discussions | A smaller, more intimate event with close access to speakers and the Linux Foundation; security talks at the OpenSSF event |

### Logistics: one building vs. the whole Strip

This was the biggest difference for me. KubeCon and Open Source Summit each take place in a
single event center, so getting between sessions takes 5–10 minutes. I could book talks back
to back and choose them purely on content. At re:Invent, location matters as much as the
topic: you plan around travel time and queues, and you get through fewer sessions each day.

### Vendor event vs. community events

Vendors are salesy at any conference, and KubeCon was no different from re:Invent there;
both expo halls were still great. Open Source Summit was the exception. Its expo hall was
small, not very salesy, and not really the focus of the event. As for the community vibe, it
was great at all three, and nothing stood out as different.

### Technical depth

re:Invent is an AWS conference, so it's no surprise that most of the talks centered on AWS
tooling. Even so, most of the sessions I attended didn't get as deep into the weeds as a
typical KubeCon or Open Source Summit talk. The big exceptions were the EKS layered security
chalk talk (CON305-R) and the Valkey caching breakout (DAT427).

## Would I go again?

Absolutely, if my goal is to network with AWS account reps and colleagues while catching up
on new AWS releases and tooling. re:Invent is great for that.

If I want deeper, more technical cloud native discussions, though, I'd pick KubeCon.

Open Source Summit has its own appeal. It's much smaller than the other two, which makes it
far more intimate: you get closer to the speakers and the Linux Foundation folks. It also
ended with the OpenSSF event, which was entirely security talks. Security is my favorite
topic, so that alone makes it worth the trip.
