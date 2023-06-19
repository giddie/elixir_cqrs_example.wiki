# CQRS Example

This project is intended as a reference for patterns that are useful when
implementing event-driven and CQRS architectures in Elixir.

## What is this?

It's a [Phoenix](https://www.phoenixframework.org/) app implementing a simple
set of requirements, split into branches where each branch uses a different
approach or architectural pattern.

The implemented behaviour models a simple warehouse containing products, where
each product has an associated quantity. The requirements have been sketched out
using an [Event Modelling](https://eventmodeling.org/) diagram that should
appear below:

![Event Model](/design/event-model.png?raw=true)

## Motivation

My feeling when approaching the topics of event-driven systems, CQRS, and event
streaming, is that these patterns do not need to be complex. They also don't
need to be (and probably shouldn't be) applied as a rigid framework for a
project. For that reason, although I commend the efforts of projects such as
[Commanded](https://hexdocs.pm/commanded), they tend to enforce a very
particular architectural vision for a project.

My intention is to instead produce building blocks that can be freely dropped
into place and modified to suit whatever the project's requirements are.

Many thanks to Derek Comartin from
[CodeOpinion](https://www.youtube.com/@CodeOpinion)'s invaluable learning
resources. I've found them incredible instructive and helpful in gaining a
thorough understanding of these topics.
