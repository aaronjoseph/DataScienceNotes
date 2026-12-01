---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Excalidraw Data

## Text Elements
CAP Theorem: What Happens During a Network Partition ^cap00001

When Node C is cut off from Nodes A and B, a distributed store must choose CP or AP. ^cap00002

1. CP (Consistency + Partition Tolerance) ^cap00004

Node A
(v2) ^cap00006

Node B
(v2) ^cap00008

sync ^cap00010

Network Split ^cap00012

Node C
(v1 stale) ^cap00014

Client
Read / Write ^cap00016

Timeout / Error
(blocks stale data) ^cap00018

queries C ^cap00020

Choose CP when stale data is unacceptable
Examples: Banking, inventory, ZooKeeper, etcd ^cap00023

2. AP (Availability + Partition Tolerance) ^cap00025

Node A
(v2) ^cap00027

Node B
(v2) ^cap00029

sync ^cap00031

Network Split ^cap00033

Node C
(v1 stale) ^cap00035

Client
Read / Write ^cap00037

200 OK: v1 (stale)
(syncs after heal) ^cap00039

queries C ^cap00041

Choose AP when uptime beats instant freshness
Examples: Feeds, carts, Cassandra, DynamoDB ^cap00044

Real networks always partition (P is mandatory)  |  No partition? Trade Latency vs Consistency (PACELC) ^cap00046

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [
    {
      "id": "cap00001",
      "type": "text",
      "x": 40,
      "y": 14,
      "width": 728,
      "height": 30,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1017,
      "version": 1,
      "versionNonce": 2031,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "CAP Theorem: What Happens During a Network Partition",
      "originalText": "CAP Theorem: What Happens During a Network Partition",
      "fontSize": 24,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cap00002",
      "type": "text",
      "x": 40,
      "y": 56,
      "width": 735,
      "height": 19,
      "angle": 0,
      "strokeColor": "#495057",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1034,
      "version": 1,
      "versionNonce": 2062,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "When Node C is cut off from Nodes A and B, a distributed store must choose CP or AP.",
      "originalText": "When Node C is cut off from Nodes A and B, a distributed store must choose CP or AP.",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cap00003",
      "type": "rectangle",
      "x": 40,
      "y": 100,
      "width": 490,
      "height": 420,
      "angle": 0,
      "strokeColor": "#1971c2",
      "backgroundColor": "#f8f9fa",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1051,
      "version": 1,
      "versionNonce": 2093,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00004",
      "type": "text",
      "x": 60,
      "y": 116,
      "width": 432,
      "height": 22,
      "angle": 0,
      "strokeColor": "#1971c2",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1068,
      "version": 1,
      "versionNonce": 2124,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "1. CP (Consistency + Partition Tolerance)",
      "originalText": "1. CP (Consistency + Partition Tolerance)",
      "fontSize": 18,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cap00005",
      "type": "rectangle",
      "x": 60,
      "y": 164,
      "width": 110,
      "height": 66,
      "angle": 0,
      "strokeColor": "#1971c2",
      "backgroundColor": "#d0ebff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1085,
      "version": 1,
      "versionNonce": 2155,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00006",
          "type": "text"
        },
        {
          "id": "cap00009",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00006",
      "type": "text",
      "x": 87.0,
      "y": 178.0,
      "width": 56,
      "height": 38,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1102,
      "version": 1,
      "versionNonce": 2186,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Node A\n(v2)",
      "originalText": "Node A\n(v2)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00005",
      "lineHeight": 1.25
    },
    {
      "id": "cap00007",
      "type": "rectangle",
      "x": 226,
      "y": 164,
      "width": 110,
      "height": 66,
      "angle": 0,
      "strokeColor": "#1971c2",
      "backgroundColor": "#d0ebff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1119,
      "version": 1,
      "versionNonce": 2217,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00008",
          "type": "text"
        },
        {
          "id": "cap00009",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00008",
      "type": "text",
      "x": 253.0,
      "y": 178.0,
      "width": 56,
      "height": 38,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1136,
      "version": 1,
      "versionNonce": 2248,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Node B\n(v2)",
      "originalText": "Node B\n(v2)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00007",
      "lineHeight": 1.25
    },
    {
      "id": "cap00009",
      "type": "arrow",
      "x": 170,
      "y": 197,
      "width": 56,
      "height": 0,
      "angle": 0,
      "strokeColor": "#1971c2",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 2
      },
      "seed": 1153,
      "version": 1,
      "versionNonce": 2279,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          56,
          0
        ]
      ],
      "startBinding": {
        "elementId": "cap00005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "cap00007",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": "arrow",
      "endArrowhead": "arrow"
    },
    {
      "id": "cap00010",
      "type": "text",
      "x": 183,
      "y": 173,
      "width": 34,
      "height": 16,
      "angle": 0,
      "strokeColor": "#1971c2",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1170,
      "version": 1,
      "versionNonce": 2310,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "sync",
      "originalText": "sync",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cap00011",
      "type": "line",
      "x": 364,
      "y": 152,
      "width": 2,
      "height": 90,
      "angle": 0,
      "strokeColor": "#e03131",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 3,
      "strokeStyle": "dashed",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 2
      },
      "seed": 1187,
      "version": 1,
      "versionNonce": 2341,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0,
          90
        ]
      ]
    },
    {
      "id": "cap00012",
      "type": "text",
      "x": 318,
      "y": 252,
      "width": 102,
      "height": 16,
      "angle": 0,
      "strokeColor": "#e03131",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1204,
      "version": 1,
      "versionNonce": 2372,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Network Split",
      "originalText": "Network Split",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cap00013",
      "type": "rectangle",
      "x": 386,
      "y": 164,
      "width": 126,
      "height": 66,
      "angle": 0,
      "strokeColor": "#e03131",
      "backgroundColor": "#ffe3e3",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1221,
      "version": 1,
      "versionNonce": 2403,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00014",
          "type": "text"
        },
        {
          "id": "cap00021",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00014",
      "type": "text",
      "x": 403.5,
      "y": 178.0,
      "width": 91,
      "height": 38,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1238,
      "version": 1,
      "versionNonce": 2434,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Node C\n(v1 stale)",
      "originalText": "Node C\n(v1 stale)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00013",
      "lineHeight": 1.25
    },
    {
      "id": "cap00015",
      "type": "rectangle",
      "x": 60,
      "y": 308,
      "width": 144,
      "height": 62,
      "angle": 0,
      "strokeColor": "#495057",
      "backgroundColor": "#f1f3f5",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1255,
      "version": 1,
      "versionNonce": 2465,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00016",
          "type": "text"
        },
        {
          "id": "cap00019",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00016",
      "type": "text",
      "x": 78.0,
      "y": 320.0,
      "width": 108,
      "height": 38,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1272,
      "version": 1,
      "versionNonce": 2496,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Client\nRead / Write",
      "originalText": "Client\nRead / Write",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00015",
      "lineHeight": 1.25
    },
    {
      "id": "cap00017",
      "type": "rectangle",
      "x": 292,
      "y": 308,
      "width": 220,
      "height": 62,
      "angle": 0,
      "strokeColor": "#e03131",
      "backgroundColor": "#ffe3e3",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1289,
      "version": 1,
      "versionNonce": 2527,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00018",
          "type": "text"
        },
        {
          "id": "cap00019",
          "type": "arrow"
        },
        {
          "id": "cap00021",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00018",
      "type": "text",
      "x": 317.5,
      "y": 320.0,
      "width": 169,
      "height": 38,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1306,
      "version": 1,
      "versionNonce": 2558,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Timeout / Error\n(blocks stale data)",
      "originalText": "Timeout / Error\n(blocks stale data)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00017",
      "lineHeight": 1.25
    },
    {
      "id": "cap00019",
      "type": "arrow",
      "x": 204,
      "y": 339,
      "width": 88,
      "height": 0,
      "angle": 0,
      "strokeColor": "#495057",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 2
      },
      "seed": 1323,
      "version": 1,
      "versionNonce": 2589,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          88,
          0
        ]
      ],
      "startBinding": {
        "elementId": "cap00015",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "cap00017",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "cap00020",
      "type": "text",
      "x": 212,
      "y": 312,
      "width": 72,
      "height": 16,
      "angle": 0,
      "strokeColor": "#495057",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1340,
      "version": 1,
      "versionNonce": 2620,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "queries C",
      "originalText": "queries C",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cap00021",
      "type": "arrow",
      "x": 449,
      "y": 230,
      "width": 0,
      "height": 78,
      "angle": 0,
      "strokeColor": "#e03131",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 2
      },
      "seed": 1357,
      "version": 1,
      "versionNonce": 2651,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0,
          78
        ]
      ],
      "startBinding": {
        "elementId": "cap00013",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "cap00017",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "cap00022",
      "type": "rectangle",
      "x": 60,
      "y": 406,
      "width": 452,
      "height": 88,
      "angle": 0,
      "strokeColor": "#1971c2",
      "backgroundColor": "#d0ebff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1374,
      "version": 1,
      "versionNonce": 2682,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00023",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00023",
      "type": "text",
      "x": 101.5,
      "y": 432.5,
      "width": 369,
      "height": 35,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1391,
      "version": 1,
      "versionNonce": 2713,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Choose CP when stale data is unacceptable\nExamples: Banking, inventory, ZooKeeper, etcd",
      "originalText": "Choose CP when stale data is unacceptable\nExamples: Banking, inventory, ZooKeeper, etcd",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00022",
      "lineHeight": 1.25
    },
    {
      "id": "cap00024",
      "type": "rectangle",
      "x": 570,
      "y": 100,
      "width": 490,
      "height": 420,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "#f8f9fa",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1408,
      "version": 1,
      "versionNonce": 2744,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00025",
      "type": "text",
      "x": 590,
      "y": 116,
      "width": 442,
      "height": 22,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1425,
      "version": 1,
      "versionNonce": 2775,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "2. AP (Availability + Partition Tolerance)",
      "originalText": "2. AP (Availability + Partition Tolerance)",
      "fontSize": 18,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cap00026",
      "type": "rectangle",
      "x": 590,
      "y": 164,
      "width": 110,
      "height": 66,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "#d3f9d8",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1442,
      "version": 1,
      "versionNonce": 2806,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00027",
          "type": "text"
        },
        {
          "id": "cap00030",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00027",
      "type": "text",
      "x": 617.0,
      "y": 178.0,
      "width": 56,
      "height": 38,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1459,
      "version": 1,
      "versionNonce": 2837,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Node A\n(v2)",
      "originalText": "Node A\n(v2)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00026",
      "lineHeight": 1.25
    },
    {
      "id": "cap00028",
      "type": "rectangle",
      "x": 756,
      "y": 164,
      "width": 110,
      "height": 66,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "#d3f9d8",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1476,
      "version": 1,
      "versionNonce": 2868,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00029",
          "type": "text"
        },
        {
          "id": "cap00030",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00029",
      "type": "text",
      "x": 783.0,
      "y": 178.0,
      "width": 56,
      "height": 38,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1493,
      "version": 1,
      "versionNonce": 2899,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Node B\n(v2)",
      "originalText": "Node B\n(v2)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00028",
      "lineHeight": 1.25
    },
    {
      "id": "cap00030",
      "type": "arrow",
      "x": 700,
      "y": 197,
      "width": 56,
      "height": 0,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 2
      },
      "seed": 1510,
      "version": 1,
      "versionNonce": 2930,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          56,
          0
        ]
      ],
      "startBinding": {
        "elementId": "cap00026",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "cap00028",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": "arrow",
      "endArrowhead": "arrow"
    },
    {
      "id": "cap00031",
      "type": "text",
      "x": 713,
      "y": 173,
      "width": 34,
      "height": 16,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1527,
      "version": 1,
      "versionNonce": 2961,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "sync",
      "originalText": "sync",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cap00032",
      "type": "line",
      "x": 894,
      "y": 152,
      "width": 2,
      "height": 90,
      "angle": 0,
      "strokeColor": "#e03131",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 3,
      "strokeStyle": "dashed",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 2
      },
      "seed": 1544,
      "version": 1,
      "versionNonce": 2992,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0,
          90
        ]
      ]
    },
    {
      "id": "cap00033",
      "type": "text",
      "x": 848,
      "y": 252,
      "width": 102,
      "height": 16,
      "angle": 0,
      "strokeColor": "#e03131",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1561,
      "version": 1,
      "versionNonce": 3023,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Network Split",
      "originalText": "Network Split",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cap00034",
      "type": "rectangle",
      "x": 916,
      "y": 164,
      "width": 126,
      "height": 66,
      "angle": 0,
      "strokeColor": "#e67700",
      "backgroundColor": "#fff3bf",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1578,
      "version": 1,
      "versionNonce": 3054,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00035",
          "type": "text"
        },
        {
          "id": "cap00042",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00035",
      "type": "text",
      "x": 933.5,
      "y": 178.0,
      "width": 91,
      "height": 38,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1595,
      "version": 1,
      "versionNonce": 3085,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Node C\n(v1 stale)",
      "originalText": "Node C\n(v1 stale)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00034",
      "lineHeight": 1.25
    },
    {
      "id": "cap00036",
      "type": "rectangle",
      "x": 590,
      "y": 308,
      "width": 144,
      "height": 62,
      "angle": 0,
      "strokeColor": "#495057",
      "backgroundColor": "#f1f3f5",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1612,
      "version": 1,
      "versionNonce": 3116,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00037",
          "type": "text"
        },
        {
          "id": "cap00040",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00037",
      "type": "text",
      "x": 608.0,
      "y": 320.0,
      "width": 108,
      "height": 38,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1629,
      "version": 1,
      "versionNonce": 3147,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Client\nRead / Write",
      "originalText": "Client\nRead / Write",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00036",
      "lineHeight": 1.25
    },
    {
      "id": "cap00038",
      "type": "rectangle",
      "x": 822,
      "y": 308,
      "width": 220,
      "height": 62,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "#d3f9d8",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1646,
      "version": 1,
      "versionNonce": 3178,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00039",
          "type": "text"
        },
        {
          "id": "cap00040",
          "type": "arrow"
        },
        {
          "id": "cap00042",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00039",
      "type": "text",
      "x": 851.5,
      "y": 320.0,
      "width": 161,
      "height": 38,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1663,
      "version": 1,
      "versionNonce": 3209,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "200 OK: v1 (stale)\n(syncs after heal)",
      "originalText": "200 OK: v1 (stale)\n(syncs after heal)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00038",
      "lineHeight": 1.25
    },
    {
      "id": "cap00040",
      "type": "arrow",
      "x": 734,
      "y": 339,
      "width": 88,
      "height": 0,
      "angle": 0,
      "strokeColor": "#495057",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 2
      },
      "seed": 1680,
      "version": 1,
      "versionNonce": 3240,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          88,
          0
        ]
      ],
      "startBinding": {
        "elementId": "cap00036",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "cap00038",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "cap00041",
      "type": "text",
      "x": 742,
      "y": 312,
      "width": 72,
      "height": 16,
      "angle": 0,
      "strokeColor": "#495057",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1697,
      "version": 1,
      "versionNonce": 3271,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "queries C",
      "originalText": "queries C",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cap00042",
      "type": "arrow",
      "x": 979,
      "y": 230,
      "width": 0,
      "height": 78,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 2
      },
      "seed": 1714,
      "version": 1,
      "versionNonce": 3302,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0,
          78
        ]
      ],
      "startBinding": {
        "elementId": "cap00034",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "cap00038",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "cap00043",
      "type": "rectangle",
      "x": 590,
      "y": 406,
      "width": 452,
      "height": 88,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "#d3f9d8",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1731,
      "version": 1,
      "versionNonce": 3333,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00044",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00044",
      "type": "text",
      "x": 631.5,
      "y": 432.5,
      "width": 369,
      "height": 35,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1748,
      "version": 1,
      "versionNonce": 3364,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Choose AP when uptime beats instant freshness\nExamples: Feeds, carts, Cassandra, DynamoDB",
      "originalText": "Choose AP when uptime beats instant freshness\nExamples: Feeds, carts, Cassandra, DynamoDB",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00043",
      "lineHeight": 1.25
    },
    {
      "id": "cap00045",
      "type": "rectangle",
      "x": 40,
      "y": 546,
      "width": 1020,
      "height": 64,
      "angle": 0,
      "strokeColor": "#6741d9",
      "backgroundColor": "#e5dbff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": {
        "type": 3
      },
      "seed": 1765,
      "version": 1,
      "versionNonce": 3395,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cap00046",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cap00046",
      "type": "text",
      "x": 130.0,
      "y": 569.0,
      "width": 840,
      "height": 18,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 1782,
      "version": 1,
      "versionNonce": 3426,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Real networks always partition (P is mandatory)  |  No partition? Trade Latency vs Consistency (PACELC)",
      "originalText": "Real networks always partition (P is mandatory)  |  No partition? Trade Latency vs Consistency (PACELC)",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cap00045",
      "lineHeight": 1.25
    }
  ],
  "appState": {
    "gridSize": 20,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```
%%
