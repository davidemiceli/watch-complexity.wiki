<p align="center">
  <img src="/davidemiceli/watch-complexity/blob/master/page/img/influence.svg"/>
</p>

### Description
_**Detect the type of influence that each node holds within a network.**_

The algorithm detects not only the influence played by every node inside a network, but also how it contributes to the overall network (for example the word-of-mouth, content creation, and diffusion of information).

Given a large dataset of connections as input, it provides a ranking of all nodes by influence score, reporting their typology of influence. Every node plays a certain role in the network and affects the other nodes in its own different way.

Technically, it is a clustering algorithm useful for understanding very large and complex networks that are also impossible to visualize, grouping their components according to their internal flows.

### Index of contents
- [**Description**](https://github.com/davidemiceli/watch-complexity/wiki/Ranked-influence-typology#description)
- [**Typologies of influence**](https://github.com/davidemiceli/watch-complexity/wiki/Ranked-influence-typology#typologies-of-influence)
- [**How to use it**](https://github.com/davidemiceli/watch-complexity/wiki/Ranked-influence-typology#how-to-use-it)
  - [**Parameters**](https://github.com/davidemiceli/watch-complexity/wiki/Ranked-influence-typology#parameters)
  - [**Results**](https://github.com/davidemiceli/watch-complexity/wiki/Ranked-influence-typology#results)

### Typologies of influence
_Ranked influence typology_ algorithm is capable to detect 19 categories of influencers.

Role | Description | Graph view
--- | --- | ---
`Amplifier` | A node that talks more than listens. It increases the flow of information. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/amplifier.svg" alt="amplifier" width="80"/></div>
`Blackhole` | When the node absorbs only a huge amount of information and does not emit anything. This node is totally inactive in producing information. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/blackhole.svg" alt="blackhole" width="120"/></div>
`Bridge` | It is a node that ties together two hubs allowing a direct passage of information. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/bridge.svg" alt="bridge" width="450"/></div>
`Chain` | It is a link in a directed word-of-mouth chain. What it receives will be passed to the next unique connected node. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/chain.svg" alt="chain" width="300"/></div>
`Channeler` | When a node directs the information channeled by a reducer or by a dam into a chain. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/channeler.svg" alt="channeler" width="350"/></div>
`Connector` | A node that only connects together two common nodes. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/connector.svg" alt="connector" width="350"/></div>
`Dam` | It listens too much but talks very little. It may also act as an information selector, collecting a lot of information to share what is the most relevant. It could be a big barrier to the spread of news too. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/dam.svg" alt="dam" width="90"/></div>
`Emitter` | It does not listen, it is only a source of information. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/emitter.svg" alt="emitter" width="70"/></div>
`Emitter branch` | It is a source of information only for the single node to which it is connected. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/emitterbranch.svg" alt="emitter branch" width="100"/></div>
`Hub` | A key node that manages the flows and strives for the distribution of information. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/hub.svg" alt="Hub" width="110"/></div>
`Idle` | It has a passive role, listens a bit and it is mute. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/idle.svg" alt="Idle" width="70"/></div>
`Low emitter` | When a node speaks little and never listen. It is a very weak emitter. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/lowemitter.svg" alt="Low emitter" width="50"/></div>
`Megamplifier` | A node that listens little but talks too much. Sometimes it could act as a megaphone to the nodes to which is connected. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/megamplifier.svg" alt="Megamplifier" width="110"/></div>
`Receiver` | It holds only incoming connections. It has a pure listening role, what it receives does not return. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/receiver.svg" alt="Receiver" width="110"/></div>
`Receiver branch` | It receives information only from the single node to which it is connected. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/receiverbranch.svg" alt="Receiver branch" width="110"/></div>
`Reducer` | It is a negative regulator for the network reducing the flow of information. It is like a Dam but not strong enough. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/reducer.svg" alt="Reducer" width="100"/></div>
`Tophub` | The most important hub of the entire network. It is often the main engine of the entire network contributing more than everyone else at the exchange of information. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/tophub.svg" alt="Tophub" width="120"/></div>
`Transceiver` | This is usually a medium or small hub balanced between production and reception of information. It receives and emits more or less the same amount of information. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/transceiver.svg" alt="Transceiver" width="90"/></div>
`Vulcano` | This node typology spreads a huge flow of information without receiving. This node is super active in producing information, but totally ignored by the incoming flow. | <div align="center"><img src="/davidemiceli/watch-complexity/blob/master/page/img/roles/vulcano.svg" alt="Vulcano" width="100"/></div>

### How to use it
```javascript
watchcomplexity.influence.typology(edges=Array[Object])
```
#### Parameters
Field | Type | Required	| Description
--- | --- | --- | ---
`edges`	| *[object]* | yes | An array of all the connections between nodes.
`edges.from` | *string*	| yes | The node's name or id where the edge start: the source node of the link.
`edges.to` | *string* | yes | The node's name or id where the edge end: the target node of the link.
`edges.weight` | *number* | yes	| The weight of the connection: how strong is the bond among the linked nodes.

##### *Example*
```javascript
// The list of edges
const edges = [
  {from: "Napoleon", to: "Myriel", weight: 1},
  {from: "Mme.Magloire", to: "Myriel", weight: 10},
  {...}
];
// Measure the influence score and detect the influence roles
const nodes = watchcomplexity.influence.typology(edges);
```
#### Results
Field | Type | Description
| --- | --- | --- |
`nodes` | *number* | The number of unique nodes.
`edges` | *number* | The number of the connections between nodes.
`distribution` | *object* | The number of nodes grouped by typology of influence.
`ranking` | *[object]* | The list of every single node with its corresponding typology and influence score. The list is ordered by influence score (in descending order), where 100 is the maximum, 0 is the minimum.<br />E.g. `[{"node":"Sempronium","role":"Hub","score":94}, { ... }]`.
`ranking.node` | *string* | The identifier name of the node.
`ranking.role` | *string* | The typology of influence: the role played by that node in the network. (For the list of all typologies and their characteristics see the relative [table](https://github.com/davidemiceli/watch-complexity/wiki/Ranked-influence-typology#typologies-of-influence)).
`ranking.score` | *float* | The influence score of the node. The score is in range 0.0-100.0.

##### *Example*
```javascript
{
 ranking: 
   [
      {node: "Marius", role: "Hub", score: 100},
      {node: "Courfeyrac", role: "Amplifier", score: 93.68029739776952},
      {node: "Enjolras", role: "Reducer", score: 92.93680297397769},
      {node: "Fantine", role: "Amplifier", score: 89.96282527881041},
      ...,
      {node: "Mme.Hucheloup", role: "Emitter", score: 39.405204460966544},
      {node: "Anzelma", role: "Low emitter", score: 34.94423791821562},
      {node: "Pontmercy", role: "Reducer", score: 33.08550185873605},
      ...
      {node: "OldMan", role: "Emitter branch", score: 1.4869888475836461},
      {node: "Napoleon", role: "Emitter branch", score: 0}
   ],
  nodes: 77,
  edges: 254,
  distribution:  {
    Blackhole: 0,
    Vulcano: 0,
    Channeler: 0,
    Chain: 0,
    Bridge: 1,
    Connector: 3,
    'Emitter branch': 15,
    'Receiver branch': 2,
    Receiver: 2,
    Emitter: 4,
    'Low emitter': 9,
    Idle: 0,
    Transceiver: 5,
    Tophub: 0,
    Hub: 1,
    Dam: 6,
    Reducer: 12,
    Megamplifier: 7,
    Amplifier: 10
  }
}
```