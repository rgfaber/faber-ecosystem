# Faber Ecosystem

[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-support-ea4aaa.svg?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/rgfaber)

<p align="center">
  <strong>AI &amp; Neuroevolution for Erlang/OTP</strong>
</p>

---

## What is Faber?

Faber ("the maker" in Latin) is an **Erlang/OTP ecosystem for evolutionary neural networks**. It provides a complete stack for evolving adaptive AI controllers using TWEANN (Topology and Weight Evolving Artificial Neural Networks) and NEAT (NeuroEvolution of Augmenting Topologies).

The ecosystem enables:

- **Topology Evolution** - Networks grow and adapt their structure
- **Population-Based Training** - Evolve populations with speciation and selection
- **Liquid Time-Constant Neurons** - Temporal dynamics for sequence processing
- **ONNX Export** - Deploy evolved networks to production inference engines
- **Distributed Evaluation** - Optionally distribute fitness evaluation across a Macula mesh

## Architecture Overview

<p align="center">
  <img src="assets/faber-ecosystem-overview.svg" alt="Faber Ecosystem Architecture" width="100%">
</p>

## Packages

| Package | Description | Links |
|---------|-------------|-------|
| **faber_tweann** | TWEANN neural networks with LTC neurons, topology evolution, and ONNX export | [GitHub](https://github.com/rgfaber/faber-tweann) \| [HexDocs](https://hexdocs.pm/faber_tweann) |
| **faber_neuroevolution** | Population-based evolutionary training with speciation, selection, and meta-controllers | [GitHub](https://github.com/rgfaber/faber-neuroevolution) \| [HexDocs](https://hexdocs.pm/faber_neuroevolution) |

## Core Capabilities

### faber_tweann - Neural Network Foundation

- **TWEANN Architecture** - Topology and Weight Evolving Artificial Neural Networks
- **LTC Neurons** - Liquid Time-Constant neurons for temporal processing
- **Plasticity** - Hebbian learning and neuromodulation
- **Custom Activations** - Extensible activation function library
- **ONNX Export** - Export evolved networks for deployment
- **Native acceleration** - Rust NIFs built from source, with a pure Erlang
  reference implementation held in agreement by a conformance test

### faber_neuroevolution - Evolutionary Framework

- **NEAT Algorithm** - NeuroEvolution of Augmenting Topologies with historical markings
- **Speciation** - Protect innovation through species-based fitness sharing
- **Island Model** - Parallel populations with periodic migration
- **Novelty Search** - Behavior-driven exploration instead of pure fitness
- **MAP-Elites** - Quality-diversity search over a behaviour archive

### Not yet implemented

These were previously listed above as capabilities. They are not implemented.
See [faber-tweann/ROADMAP.md](https://github.com/rgfaber/faber-tweann/blob/master/ROADMAP.md)
and [faber-neuroevolution/ROADMAP.md](https://github.com/rgfaber/faber-neuroevolution/blob/master/ROADMAP.md).

- **Substrate Networks** - `genotype.erl` raises `substrate_not_implemented`
- **HyperNEAT / CPPNs** - no CPPN or substrate module exists in either package
- **Meta-Controller learning** - the controller runs a real forward pass, but
  its weights are frozen at random initialisation and never updated
- **Liquid Conglomerate** - the L2/L1/L0 chain runs; the 13 silos are
  implemented but unconnected, and the weight update rule has no credit
  assignment

## Dependency Flow

<p align="center">
  <img src="assets/dependency-flow.svg" alt="Faber Dependency Flow" width="100%">
</p>

## Quick Start

### Erlang (rebar.config)

Add Faber packages to your `rebar.config`:

```erlang
{deps, [
    {faber_tweann, "~> 2.0"},
    {faber_neuroevolution, "~> 1.2"}
]}.
```

### Elixir (mix.exs)

```elixir
defp deps do
  [
    {:faber_tweann, "~> 2.0"},
    {:faber_neuroevolution, "~> 1.2"}
  ]
end
```

### Basic Usage

```erlang
%% Create a minimal genotype
genotype:init_db(),
SpecieId = genotype:generate_id(specie),
AgentId  = genotype:generate_id(agent),
Constraint = #constraint{morphology = xor_mimic},
genotype:construct_Agent(SpecieId, AgentId, Constraint),

%% Mutate topology and weights
genome_mutator:mutate(AgentId),

%% Compile to a network and evaluate
{ok, Network} = network_evaluator:from_genotype(AgentId),
Outputs = network_evaluator:evaluate(Network, [0.5, 0.8]).
```

> The previous version of this snippet called
> `faber_tweann_genotype:construct/2`, `faber_tweann_morphology:xor_mimic/0`
> and `faber_tweann_phenotype:from_genotype/1` + `activate/2`. **None of those
> modules exist.** The real modules are `genotype`, `morphology` and
> `network_evaluator`.

## Use Cases

- **Robotics** - Evolve controllers for locomotion, grasping, and navigation
- **Game AI** - Adaptive opponents that learn and improve over generations
- **Adaptive Controllers** - Self-tuning systems for dynamic environments
- **Swarm Intelligence** - Cooperative multi-agent behaviors via co-evolution
- **Signal Processing** - Temporal pattern recognition with LTC neurons
- **Anomaly Detection** - Novelty search for identifying unusual patterns

## Related Ecosystems

Faber is designed to work alongside these independent ecosystems:

### Macula - Decentralized Infrastructure ([macula-io](https://github.com/macula-io))

HTTP/3 mesh networking for distributing fitness evaluation across edge nodes. Faber populations can optionally use the Macula mesh for parallel evaluation.

> See [macula-ecosystem](https://github.com/macula-io/macula-ecosystem) for full documentation.

### Reckon - Event Sourcing & CQRS ([reckon-db-org](https://github.com/reckon-db-org))

BEAM-native event sourcing stack. Applications using Faber for AI can persist evolution history and training state using Reckon's event store.

> See [reckon-ecosystem](https://github.com/reckon-db-org/reckon-ecosystem) for full documentation.

### Hecate - AI-Powered Developer Studio ([hecate-social](https://github.com/hecate-social))

Developer studio that orchestrates venture lifecycles. Hecate can use Faber for AI-assisted code generation and adaptive development workflows.

> See [hecate-ecosystem](https://github.com/hecate-social/hecate-ecosystem) for full documentation.

## Academic References

The Faber ecosystem implements algorithms from foundational neuroevolution research:

- **Neuroevolution in Erlang (foundational)** - Sher, G.I. (2013). *Handbook of Neuroevolution Through Erlang.* Springer, New York. ISBN 978-1-4614-4462-6. — the cornerstone text for TWEANN and neuroevolution on the BEAM, and the direct inspiration for Faber's architecture.
- **NEAT** - Stanley, K.O. & Miikkulainen, R. (2002). *Evolving Neural Networks through Augmenting Topologies.* Evolutionary Computation, 10(2), 99-127.
- **HyperNEAT** - Stanley, K.O., D'Ambrosio, D.B. & Gauci, J. (2009). *A Hypercube-Based Encoding for Evolving Large-Scale Neural Networks.* Artificial Life, 15(2), 185-212.
- **TWEANN** - Stanley, K.O. & Miikkulainen, R. (2004). *Competitive Coevolution through Evolutionary Complexification.* JAIR, 21, 63-100.
- **Novelty Search** - Lehman, J. & Stanley, K.O. (2011). *Abandoning Objectives: Evolution Through the Search for Novelty Alone.* Evolutionary Computation, 19(2), 189-223.
- **LTC Networks** - Hasani, R. et al. (2021). *Liquid Time-constant Networks.* AAAI Conference on Artificial Intelligence.
- **Neuromodulation** - Soltoggio, A., Bullinaria, J.A., Mattiussi, C., Durr, P. & Floreano, D. (2008). *Evolutionary Advantages of Neuromodulated Plasticity in Dynamic, Reward-based Scenarios.* ALIFE XI.

## Community

- **Faber**: [rgfaber](https://github.com/rgfaber) on GitHub | Search `faber` on [hex.pm](https://hex.pm)
- **Macula**: [macula-io](https://github.com/macula-io) on GitHub
- **Reckon**: [reckon-db-org](https://github.com/reckon-db-org) on GitHub
- **Hecate**: [hecate-social](https://github.com/hecate-social) on GitHub
- **Issues**: Report bugs on the respective repositories

## License

MIT - See [LICENSE](LICENSE) for details.

---

<p align="center">
  <sub>Built with the BEAM</sub>
</p>
