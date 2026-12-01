---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Excalidraw Data

## Text Elements
Key-Value Store: Node Write Path & Read Path (LSM Storage Engine) ^kvwr0001

Writes append sequentially for speed; reads check RAM first and use Bloom filters to skip disk SSTables. ^kvwr0002

Write Path (Sequential = Fast) ^kvwr0004

1. Write Request: put(k, v) ^kvwr0006

2. Append Commit Log
(Disk - sequential I/O)
Crash recovery WAL ^kvwr0008

3. Write to Memtable
(RAM - sorted tree)
Immediate fast ACK ^kvwr0010

4. Flush to SSTable (Disk)
Immutable sorted string tables
when Memtable hits threshold ^kvwr0012

Background Compaction
Merge SSTables, drop tombstones
& keep latest key versions ^kvwr0014

Read Path (Memory -> Filter -> Disk) ^kvwr0020

1. Read Request: get(k) ^kvwr0022

2. Check Memtable (RAM)
Is key in memory? ^kvwr0024

HIT:
Return immediately! ^kvwr0026

3. MISS -> Bloom Filter
Quickly rules out SSTables
without disk seeks ^kvwr0028

4. Read Matching SSTable(s)
Fetch candidate disk blocks ^kvwr0030

5. Merge Newest & Return ^kvwr0032

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [
    {
      "id": "kvwr0001",
      "type": "text",
      "x": 30,
      "y": 18,
      "width": 1030.0,
      "height": 32.4,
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
      "seed": 14646,
      "version": 1,
      "versionNonce": 14783,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Key-Value Store: Node Write Path & Read Path (LSM Storage Engine)",
      "originalText": "Key-Value Store: Node Write Path & Read Path (LSM Storage Engine)",
      "fontSize": 24,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0002",
      "type": "text",
      "x": 30,
      "y": 62,
      "width": 1030.0,
      "height": 20.2,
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
      "seed": 14920,
      "version": 1,
      "versionNonce": 15057,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Writes append sequentially for speed; reads check RAM first and use Bloom filters to skip disk SSTables.",
      "originalText": "Writes append sequentially for speed; reads check RAM first and use Bloom filters to skip disk SSTables.",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0003",
      "type": "rectangle",
      "x": 30,
      "y": 108,
      "width": 470,
      "height": 540,
      "angle": 0,
      "strokeColor": "#ced4da",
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
      "seed": 15194,
      "version": 1,
      "versionNonce": 15331,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0004",
      "type": "text",
      "x": 56,
      "y": 128,
      "width": 367.0,
      "height": 24.3,
      "angle": 0,
      "strokeColor": "#2b8a3e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 15468,
      "version": 1,
      "versionNonce": 15605,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Write Path (Sequential = Fast)",
      "originalText": "Write Path (Sequential = Fast)",
      "fontSize": 18,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0005",
      "type": "rectangle",
      "x": 130,
      "y": 178,
      "width": 270,
      "height": 54,
      "angle": 0,
      "strokeColor": "#5f3dc4",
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
      "seed": 15742,
      "version": 1,
      "versionNonce": 15879,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0006",
          "type": "text"
        },
        {
          "id": "kvwr0015",
          "type": "arrow"
        },
        {
          "id": "kvwr0016",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0006",
      "type": "text",
      "x": 139,
      "y": 195.6,
      "width": 252,
      "height": 18.8,
      "angle": 0,
      "strokeColor": "#5f3dc4",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 16016,
      "version": 1,
      "versionNonce": 16153,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "1. Write Request: put(k, v)",
      "originalText": "1. Write Request: put(k, v)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0005",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0007",
      "type": "rectangle",
      "x": 56,
      "y": 286,
      "width": 200,
      "height": 82,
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
      "seed": 16290,
      "version": 1,
      "versionNonce": 16427,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0008",
          "type": "text"
        },
        {
          "id": "kvwr0015",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0008",
      "type": "text",
      "x": 65,
      "y": 300.8,
      "width": 182,
      "height": 52.5,
      "angle": 0,
      "strokeColor": "#e67700",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 16564,
      "version": 1,
      "versionNonce": 16701,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "2. Append Commit Log\n(Disk - sequential I/O)\nCrash recovery WAL",
      "originalText": "2. Append Commit Log\n(Disk - sequential I/O)\nCrash recovery WAL",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0007",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0009",
      "type": "rectangle",
      "x": 276,
      "y": 286,
      "width": 200,
      "height": 82,
      "angle": 0,
      "strokeColor": "#2b8a3e",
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
      "seed": 16838,
      "version": 1,
      "versionNonce": 16975,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0010",
          "type": "text"
        },
        {
          "id": "kvwr0016",
          "type": "arrow"
        },
        {
          "id": "kvwr0017",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0010",
      "type": "text",
      "x": 285,
      "y": 300.8,
      "width": 182,
      "height": 52.5,
      "angle": 0,
      "strokeColor": "#2b8a3e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 17112,
      "version": 1,
      "versionNonce": 17249,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "3. Write to Memtable\n(RAM - sorted tree)\nImmediate fast ACK",
      "originalText": "3. Write to Memtable\n(RAM - sorted tree)\nImmediate fast ACK",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0009",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0011",
      "type": "rectangle",
      "x": 130,
      "y": 428,
      "width": 270,
      "height": 76,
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
      "seed": 17386,
      "version": 1,
      "versionNonce": 17523,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0012",
          "type": "text"
        },
        {
          "id": "kvwr0017",
          "type": "arrow"
        },
        {
          "id": "kvwr0018",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0012",
      "type": "text",
      "x": 139,
      "y": 439.8,
      "width": 252,
      "height": 52.5,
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
      "seed": 17660,
      "version": 1,
      "versionNonce": 17797,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "4. Flush to SSTable (Disk)\nImmutable sorted string tables\nwhen Memtable hits threshold",
      "originalText": "4. Flush to SSTable (Disk)\nImmutable sorted string tables\nwhen Memtable hits threshold",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0011",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0013",
      "type": "rectangle",
      "x": 130,
      "y": 546,
      "width": 270,
      "height": 72,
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
      "seed": 17934,
      "version": 1,
      "versionNonce": 18071,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0014",
          "type": "text"
        },
        {
          "id": "kvwr0018",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0014",
      "type": "text",
      "x": 139,
      "y": 555.8,
      "width": 252,
      "height": 52.5,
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
      "seed": 18208,
      "version": 1,
      "versionNonce": 18345,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Background Compaction\nMerge SSTables, drop tombstones\n& keep latest key versions",
      "originalText": "Background Compaction\nMerge SSTables, drop tombstones\n& keep latest key versions",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0013",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0015",
      "type": "arrow",
      "x": 210,
      "y": 232,
      "width": 54,
      "height": 50,
      "angle": 0,
      "strokeColor": "#e67700",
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
      "seed": 18482,
      "version": 1,
      "versionNonce": 18619,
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
          -54,
          50
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "kvwr0005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "kvwr0007",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "kvwr0016",
      "type": "arrow",
      "x": 315,
      "y": 232,
      "width": 61,
      "height": 50,
      "angle": 0,
      "strokeColor": "#2b8a3e",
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
      "seed": 18756,
      "version": 1,
      "versionNonce": 18893,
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
          61,
          50
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "kvwr0005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "kvwr0009",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "kvwr0017",
      "type": "arrow",
      "x": 376,
      "y": 368,
      "width": 86,
      "height": 56,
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
      "seed": 19030,
      "version": 1,
      "versionNonce": 19167,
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
          -86,
          56
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "kvwr0009",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "kvwr0011",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "kvwr0018",
      "type": "arrow",
      "x": 265,
      "y": 504,
      "width": 0,
      "height": 38,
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
      "seed": 19304,
      "version": 1,
      "versionNonce": 19441,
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
          38
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "kvwr0011",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "kvwr0013",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "kvwr0019",
      "type": "rectangle",
      "x": 530,
      "y": 108,
      "width": 490,
      "height": 540,
      "angle": 0,
      "strokeColor": "#ced4da",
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
      "seed": 19578,
      "version": 1,
      "versionNonce": 19715,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0020",
      "type": "text",
      "x": 556,
      "y": 128,
      "width": 437.2,
      "height": 24.3,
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
      "seed": 19852,
      "version": 1,
      "versionNonce": 19989,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Read Path (Memory -> Filter -> Disk)",
      "originalText": "Read Path (Memory -> Filter -> Disk)",
      "fontSize": 18,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0021",
      "type": "rectangle",
      "x": 640,
      "y": 178,
      "width": 270,
      "height": 54,
      "angle": 0,
      "strokeColor": "#5f3dc4",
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
      "seed": 20126,
      "version": 1,
      "versionNonce": 20263,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0022",
          "type": "text"
        },
        {
          "id": "kvwr0033",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0022",
      "type": "text",
      "x": 649,
      "y": 195.6,
      "width": 252,
      "height": 18.8,
      "angle": 0,
      "strokeColor": "#5f3dc4",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 20400,
      "version": 1,
      "versionNonce": 20537,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "1. Read Request: get(k)",
      "originalText": "1. Read Request: get(k)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0021",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0023",
      "type": "rectangle",
      "x": 640,
      "y": 270,
      "width": 270,
      "height": 66,
      "angle": 0,
      "strokeColor": "#2b8a3e",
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
      "seed": 20674,
      "version": 1,
      "versionNonce": 20811,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0024",
          "type": "text"
        },
        {
          "id": "kvwr0033",
          "type": "arrow"
        },
        {
          "id": "kvwr0034",
          "type": "arrow"
        },
        {
          "id": "kvwr0035",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0024",
      "type": "text",
      "x": 649,
      "y": 285.5,
      "width": 252,
      "height": 35.0,
      "angle": 0,
      "strokeColor": "#2b8a3e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 20948,
      "version": 1,
      "versionNonce": 21085,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "2. Check Memtable (RAM)\nIs key in memory?",
      "originalText": "2. Check Memtable (RAM)\nIs key in memory?",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0023",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0025",
      "type": "rectangle",
      "x": 556,
      "y": 376,
      "width": 168,
      "height": 66,
      "angle": 0,
      "strokeColor": "#2b8a3e",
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
      "seed": 21222,
      "version": 1,
      "versionNonce": 21359,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0026",
          "type": "text"
        },
        {
          "id": "kvwr0034",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0026",
      "type": "text",
      "x": 565,
      "y": 391.5,
      "width": 150,
      "height": 35.0,
      "angle": 0,
      "strokeColor": "#2b8a3e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 21496,
      "version": 1,
      "versionNonce": 21633,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "HIT:\nReturn immediately!",
      "originalText": "HIT:\nReturn immediately!",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0025",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0027",
      "type": "rectangle",
      "x": 756,
      "y": 376,
      "width": 240,
      "height": 74,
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
      "seed": 21770,
      "version": 1,
      "versionNonce": 21907,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0028",
          "type": "text"
        },
        {
          "id": "kvwr0035",
          "type": "arrow"
        },
        {
          "id": "kvwr0036",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0028",
      "type": "text",
      "x": 765,
      "y": 386.8,
      "width": 222,
      "height": 52.5,
      "angle": 0,
      "strokeColor": "#e67700",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 22044,
      "version": 1,
      "versionNonce": 22181,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "3. MISS -> Bloom Filter\nQuickly rules out SSTables\nwithout disk seeks",
      "originalText": "3. MISS -> Bloom Filter\nQuickly rules out SSTables\nwithout disk seeks",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0027",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0029",
      "type": "rectangle",
      "x": 756,
      "y": 488,
      "width": 240,
      "height": 68,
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
      "seed": 22318,
      "version": 1,
      "versionNonce": 22455,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0030",
          "type": "text"
        },
        {
          "id": "kvwr0036",
          "type": "arrow"
        },
        {
          "id": "kvwr0037",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0030",
      "type": "text",
      "x": 765,
      "y": 504.5,
      "width": 222,
      "height": 35.0,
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
      "seed": 22592,
      "version": 1,
      "versionNonce": 22729,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "4. Read Matching SSTable(s)\nFetch candidate disk blocks",
      "originalText": "4. Read Matching SSTable(s)\nFetch candidate disk blocks",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0029",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0031",
      "type": "rectangle",
      "x": 640,
      "y": 582,
      "width": 270,
      "height": 48,
      "angle": 0,
      "strokeColor": "#5f3dc4",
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
      "seed": 22866,
      "version": 1,
      "versionNonce": 23003,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "kvwr0032",
          "type": "text"
        },
        {
          "id": "kvwr0037",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "kvwr0032",
      "type": "text",
      "x": 649,
      "y": 597.2,
      "width": 252,
      "height": 17.5,
      "angle": 0,
      "strokeColor": "#5f3dc4",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 23140,
      "version": 1,
      "versionNonce": 23277,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "5. Merge Newest & Return",
      "originalText": "5. Merge Newest & Return",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "kvwr0031",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "kvwr0033",
      "type": "arrow",
      "x": 775,
      "y": 232,
      "width": 0,
      "height": 34,
      "angle": 0,
      "strokeColor": "#5f3dc4",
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
      "seed": 23414,
      "version": 1,
      "versionNonce": 23551,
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
          34
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "kvwr0021",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "kvwr0023",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "kvwr0034",
      "type": "arrow",
      "x": 700,
      "y": 336,
      "width": 60,
      "height": 36,
      "angle": 0,
      "strokeColor": "#2b8a3e",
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
      "seed": 23688,
      "version": 1,
      "versionNonce": 23825,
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
          -60,
          36
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "kvwr0023",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "kvwr0025",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "kvwr0035",
      "type": "arrow",
      "x": 830,
      "y": 336,
      "width": 46,
      "height": 36,
      "angle": 0,
      "strokeColor": "#e67700",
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
      "seed": 23962,
      "version": 1,
      "versionNonce": 24099,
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
          46,
          36
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "kvwr0023",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "kvwr0027",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "kvwr0036",
      "type": "arrow",
      "x": 876,
      "y": 450,
      "width": 0,
      "height": 34,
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
      "seed": 24236,
      "version": 1,
      "versionNonce": 24373,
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
          34
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "kvwr0027",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "kvwr0029",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "kvwr0037",
      "type": "arrow",
      "x": 876,
      "y": 556,
      "width": 56,
      "height": 22,
      "angle": 0,
      "strokeColor": "#5f3dc4",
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
      "seed": 24510,
      "version": 1,
      "versionNonce": 24647,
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
          -56,
          22
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "kvwr0029",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "kvwr0031",
        "focus": 0,
        "gap": 4
      }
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
