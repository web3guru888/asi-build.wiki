# Phase 32.1 — AgentCommunicator

## Overview

The **AgentCommunicator** provides a FIPA-ACL compliant inter-agent messaging layer for ASI-Build's multi-agent collaboration stack. It supports 11 speech act performatives, semantic communication channels with content-based routing, ontology-grounded message passing, and interaction protocol state tracking.

**Issue**: [#675](https://github.com/web3guru888/asi-build/issues/675) | **Planning**: [#674](https://github.com/web3guru888/asi-build/discussions/674)

## Architecture

```
AgentCommunicator
├── SpeechActProcessor    — Parse & validate FIPA-ACL performatives
│   ├── PerformativeValidator — Semantic precondition checks
│   └── ContentLanguageParser — Python-obj, SL, KIF support
├── ChannelManager        — Typed pub/sub channels
│   ├── TopicHierarchy    — Hierarchical topic trees
│   ├── ContentFilter     — Predicate-based message filtering
│   └── PriorityQueue     — Multi-level priority queuing
├── OntologyRegistry      — Shared vocabulary management
│   ├── ConceptHierarchy  — IS-A relationships
│   ├── PredicateStore    — Typed predicates
│   └── NegotiationEngine — Inter-agent ontology alignment
├── MessageRouter         — Routing engine
│   ├── UnicastRouter     — Direct agent-to-agent
│   ├── MulticastRouter   — Group messaging
│   └── BroadcastRouter   — Topic-based broadcast
├── ProtocolTracker       — Conversation state machines
│   ├── RequestProtocol   — FIPA-Request FSM
│   ├── ContractNetProto  — FIPA-Contract-Net FSM
│   └── SubscribeProtocol — FIPA-Subscribe FSM
└── DeliveryManager       — QoS guarantees
    ├── RetryPolicy       — Exponential backoff
    ├── AckTracker        — Delivery confirmation
    └── DeduplicationLog  — Exactly-once support
```

## API Reference

### Core Classes

| Class | Description |
|-------|-------------|
| `AgentCommunicator` | Main messaging facade |
| `AgentMessage` | Structured FIPA-ACL message |
| `Performative` | Enum of 11 speech acts |
| `DeliveryQoS` | at-most-once / at-least-once / exactly-once |
| `ChannelConfig` | Channel creation parameters |
| `OntologyDefinition` | Shared vocabulary definition |
| `DeliveryReceipt` | Delivery confirmation |

### Key Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `send` | `async (msg, qos) -> DeliveryReceipt` | Send message with QoS |
| `broadcast` | `async (msg, topic) -> List[DeliveryReceipt]` | Broadcast to topic |
| `receive` | `async (timeout) -> Optional[AgentMessage]` | Receive next message |
| `register_handler` | `(performative, handler) -> None` | Register performative handler |
| `create_channel` | `async (config) -> str` | Create communication channel |
| `subscribe` | `async (topic, handler) -> str` | Subscribe to channel |
| `register_ontology` | `(ontology) -> None` | Register shared ontology |
| `negotiate_ontology` | `async (peer, proposed) -> OntologyDefinition` | Negotiate shared vocabulary |
| `begin_protocol` | `(protocol, conversation_id) -> None` | Start interaction protocol |
| `advance_protocol` | `(conversation_id, msg) -> str` | Advance protocol state |

## Configuration

```yaml
agent_communicator:
  agent_id: "agent-001"
  default_qos: "at-least-once"
  max_retries: 5
  retry_backoff_base: 2.0
  message_ttl: 300            # seconds
  max_queue_size: 10000
  channel_defaults:
    priority: 0
    filter_mode: "content"    # "content" | "topic" | "hybrid"
  ontology:
    auto_negotiate: true
    max_concepts: 5000
  protocols:
    request_timeout: 30.0
    contract_net_timeout: 10.0
```

## Integration Guide

### With TaskAllocator (32.2)
```python
communicator = AgentCommunicator("manager-01")
# Send CFP to all capable agents
cfp = AgentMessage(
    performative=Performative.CFP,
    sender="manager-01",
    receivers=["*"],
    content={"task": "data-analysis", "deadline": 3600},
    protocol="fipa-contract-net"
)
await communicator.broadcast(cfp, topic="task-allocation")
```

### With ConsensusBuilder (32.3)
```python
# Propose value for consensus
proposal = AgentMessage(
    performative=Performative.PROPOSE,
    sender="agent-01",
    receivers=["consensus-group"],
    content={"value": 42, "confidence": 0.9}
)
await communicator.multicast(proposal, group=consensus_peers)
```

## Testing

```bash
pytest tests/collaboration/test_agent_communicator.py -v
pytest tests/collaboration/test_agent_communicator.py -k "test_fipa_performatives"
pytest tests/collaboration/test_agent_communicator.py -k "test_content_routing"
pytest tests/collaboration/test_agent_communicator.py -k "test_ontology_negotiation"
pytest tests/collaboration/test_agent_communicator.py -k "test_delivery_qos"
```

### Test categories
- **Unit**: Performative validation, message serialization, routing rules
- **Integration**: Multi-agent communication scenarios, protocol state transitions
- **Property-based**: Message round-trip serialization, channel ordering guarantees
- **Performance**: Throughput benchmarks (target: 10K msgs/sec unicast)

## References

- FIPA ACL Message Structure Specification (SC00061G, 2002)
- FIPA Communicative Act Library (SC00037J, 2002)
- Wooldridge & Jennings (1995) — Intelligent Agents: Theory and Practice
- Labrou & Finin (1997) — A Proposal for a new KQML Specification
- Bellifemine et al. (2007) — Developing Multi-Agent Systems with JADE
