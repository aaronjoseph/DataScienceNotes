---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Excalidraw Data

## Text Elements
Snowflake 64-Bit Distributed ID Layout ^idsf0001

Each 64-bit integer packs 5 fields from MSB (bit 63) to LSB (bit 0) for chronological sorting. ^idsf0002

bit 63 ^idsf0003

Sign
(1 bit) ^idsf0005

Always 0
(Signed positive
64-bit integer) ^idsf0007

bits 62..22 ^idsf0009

Timestamp (41 bits) ^idsf0011

ms since custom epoch
2^41 - 1 ms ~ 69.7 years ^idsf0013

bits 21..17 ^idsf0015

Datacenter
(5 bits) ^idsf0017

Up to 2^5 = 32
datacenters ^idsf0019

bits 16..12 ^idsf0021

Machine
(5 bits) ^idsf0023

Up to 2^5 = 32
machines / DC
(1,024 total) ^idsf0025

bits 11..0 ^idsf0027

Sequence (12 bits) ^idsf0029

2^12 = 4,096 IDs / ms
per machine (~4.1M / sec) ^idsf0031

Bit-Packing Formula:
ID = (timestamp_ms << 22) | (datacenter_id << 17) | (machine_id << 12) | sequence
Worked example (ts=1000, dc=3, machine=7, seq=12):  4,194,304,000 + 393,216 + 28,672 + 12 = 4,194,725,900 ^idsf0034

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [
    {
      "id": "idsf0001",
      "type": "text",
      "x": 30,
      "y": 18,
      "width": 608.8,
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
      "seed": 11714,
      "version": 1,
      "versionNonce": 11851,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Snowflake 64-Bit Distributed ID Layout",
      "originalText": "Snowflake 64-Bit Distributed ID Layout",
      "fontSize": 24,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0002",
      "type": "text",
      "x": 30,
      "y": 62,
      "width": 932.5,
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
      "seed": 11988,
      "version": 1,
      "versionNonce": 12125,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Each 64-bit integer packs 5 fields from MSB (bit 63) to LSB (bit 0) for chronological sorting.",
      "originalText": "Each 64-bit integer packs 5 fields from MSB (bit 63) to LSB (bit 0) for chronological sorting.",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0003",
      "type": "text",
      "x": 30,
      "y": 114,
      "width": 130,
      "height": 22,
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
      "seed": 12262,
      "version": 1,
      "versionNonce": 12399,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "bit 63",
      "originalText": "bit 63",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0004",
      "type": "rectangle",
      "x": 30,
      "y": 150,
      "width": 130,
      "height": 74,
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
      "seed": 12536,
      "version": 1,
      "versionNonce": 12673,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0005",
          "type": "text"
        },
        {
          "id": "idsf0008",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0005",
      "type": "text",
      "x": 42,
      "y": 168.2,
      "width": 106,
      "height": 37.5,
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
      "seed": 12810,
      "version": 1,
      "versionNonce": 12947,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Sign\n(1 bit)",
      "originalText": "Sign\n(1 bit)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0004",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0006",
      "type": "rectangle",
      "x": 30,
      "y": 286,
      "width": 130,
      "height": 108,
      "angle": 0,
      "strokeColor": "#495057",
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
      "seed": 13084,
      "version": 1,
      "versionNonce": 13221,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0007",
          "type": "text"
        },
        {
          "id": "idsf0008",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0007",
      "type": "text",
      "x": 42,
      "y": 315.6,
      "width": 106,
      "height": 48.8,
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
      "seed": 13358,
      "version": 1,
      "versionNonce": 13495,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Always 0\n(Signed positive\n64-bit integer)",
      "originalText": "Always 0\n(Signed positive\n64-bit integer)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0006",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0008",
      "type": "arrow",
      "x": 95.0,
      "y": 224,
      "width": 0.0,
      "height": 58,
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
      "seed": 13632,
      "version": 1,
      "versionNonce": 13769,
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
          0.0,
          58
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "idsf0004",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "idsf0006",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "idsf0009",
      "type": "text",
      "x": 168,
      "y": 114,
      "width": 300,
      "height": 22,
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
      "seed": 13906,
      "version": 1,
      "versionNonce": 14043,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "bits 62..22",
      "originalText": "bits 62..22",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0010",
      "type": "rectangle",
      "x": 168,
      "y": 150,
      "width": 300,
      "height": 74,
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
      "seed": 14180,
      "version": 1,
      "versionNonce": 14317,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0011",
          "type": "text"
        },
        {
          "id": "idsf0014",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0011",
      "type": "text",
      "x": 180,
      "y": 177.6,
      "width": 276,
      "height": 18.8,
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
      "seed": 14454,
      "version": 1,
      "versionNonce": 14591,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Timestamp (41 bits)",
      "originalText": "Timestamp (41 bits)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0010",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0012",
      "type": "rectangle",
      "x": 168,
      "y": 286,
      "width": 300,
      "height": 108,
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
      "seed": 14728,
      "version": 1,
      "versionNonce": 14865,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0013",
          "type": "text"
        },
        {
          "id": "idsf0014",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0013",
      "type": "text",
      "x": 180,
      "y": 323.8,
      "width": 276,
      "height": 32.5,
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
      "seed": 15002,
      "version": 1,
      "versionNonce": 15139,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "ms since custom epoch\n2^41 - 1 ms ~ 69.7 years",
      "originalText": "ms since custom epoch\n2^41 - 1 ms ~ 69.7 years",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0012",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0014",
      "type": "arrow",
      "x": 318.0,
      "y": 224,
      "width": 0.0,
      "height": 58,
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
      "seed": 15276,
      "version": 1,
      "versionNonce": 15413,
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
          0.0,
          58
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "idsf0010",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "idsf0012",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "idsf0015",
      "type": "text",
      "x": 476,
      "y": 114,
      "width": 152,
      "height": 22,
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
      "seed": 15550,
      "version": 1,
      "versionNonce": 15687,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "bits 21..17",
      "originalText": "bits 21..17",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0016",
      "type": "rectangle",
      "x": 476,
      "y": 150,
      "width": 152,
      "height": 74,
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
      "seed": 15824,
      "version": 1,
      "versionNonce": 15961,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0017",
          "type": "text"
        },
        {
          "id": "idsf0020",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0017",
      "type": "text",
      "x": 488,
      "y": 168.2,
      "width": 128,
      "height": 37.5,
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
      "seed": 16098,
      "version": 1,
      "versionNonce": 16235,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Datacenter\n(5 bits)",
      "originalText": "Datacenter\n(5 bits)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0016",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0018",
      "type": "rectangle",
      "x": 476,
      "y": 286,
      "width": 152,
      "height": 108,
      "angle": 0,
      "strokeColor": "#5f3dc4",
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
      "seed": 16372,
      "version": 1,
      "versionNonce": 16509,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0019",
          "type": "text"
        },
        {
          "id": "idsf0020",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0019",
      "type": "text",
      "x": 488,
      "y": 323.8,
      "width": 128,
      "height": 32.5,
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
      "seed": 16646,
      "version": 1,
      "versionNonce": 16783,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Up to 2^5 = 32\ndatacenters",
      "originalText": "Up to 2^5 = 32\ndatacenters",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0018",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0020",
      "type": "arrow",
      "x": 552.0,
      "y": 224,
      "width": 0.0,
      "height": 58,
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
      "seed": 16920,
      "version": 1,
      "versionNonce": 17057,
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
          0.0,
          58
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "idsf0016",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "idsf0018",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "idsf0021",
      "type": "text",
      "x": 636,
      "y": 114,
      "width": 152,
      "height": 22,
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
      "seed": 17194,
      "version": 1,
      "versionNonce": 17331,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "bits 16..12",
      "originalText": "bits 16..12",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0022",
      "type": "rectangle",
      "x": 636,
      "y": 150,
      "width": 152,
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
      "seed": 17468,
      "version": 1,
      "versionNonce": 17605,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0023",
          "type": "text"
        },
        {
          "id": "idsf0026",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0023",
      "type": "text",
      "x": 648,
      "y": 168.2,
      "width": 128,
      "height": 37.5,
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
      "seed": 17742,
      "version": 1,
      "versionNonce": 17879,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Machine\n(5 bits)",
      "originalText": "Machine\n(5 bits)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0022",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0024",
      "type": "rectangle",
      "x": 636,
      "y": 286,
      "width": 152,
      "height": 108,
      "angle": 0,
      "strokeColor": "#e67700",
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
      "seed": 18016,
      "version": 1,
      "versionNonce": 18153,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0025",
          "type": "text"
        },
        {
          "id": "idsf0026",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0025",
      "type": "text",
      "x": 648,
      "y": 315.6,
      "width": 128,
      "height": 48.8,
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
      "seed": 18290,
      "version": 1,
      "versionNonce": 18427,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Up to 2^5 = 32\nmachines / DC\n(1,024 total)",
      "originalText": "Up to 2^5 = 32\nmachines / DC\n(1,024 total)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0024",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0026",
      "type": "arrow",
      "x": 712.0,
      "y": 224,
      "width": 0.0,
      "height": 58,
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
      "seed": 18564,
      "version": 1,
      "versionNonce": 18701,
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
          0.0,
          58
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "idsf0022",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "idsf0024",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "idsf0027",
      "type": "text",
      "x": 796,
      "y": 114,
      "width": 232,
      "height": 22,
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
      "seed": 18838,
      "version": 1,
      "versionNonce": 18975,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "bits 11..0",
      "originalText": "bits 11..0",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "top",
      "containerId": null,
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0028",
      "type": "rectangle",
      "x": 796,
      "y": 150,
      "width": 232,
      "height": 74,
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
      "seed": 19112,
      "version": 1,
      "versionNonce": 19249,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0029",
          "type": "text"
        },
        {
          "id": "idsf0032",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0029",
      "type": "text",
      "x": 808,
      "y": 177.6,
      "width": 208,
      "height": 18.8,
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
      "seed": 19386,
      "version": 1,
      "versionNonce": 19523,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Sequence (12 bits)",
      "originalText": "Sequence (12 bits)",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0028",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0030",
      "type": "rectangle",
      "x": 796,
      "y": 286,
      "width": 232,
      "height": 108,
      "angle": 0,
      "strokeColor": "#2b8a3e",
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
      "seed": 19660,
      "version": 1,
      "versionNonce": 19797,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0031",
          "type": "text"
        },
        {
          "id": "idsf0032",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0031",
      "type": "text",
      "x": 808,
      "y": 323.8,
      "width": 208,
      "height": 32.5,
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
      "seed": 19934,
      "version": 1,
      "versionNonce": 20071,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "2^12 = 4,096 IDs / ms\nper machine (~4.1M / sec)",
      "originalText": "2^12 = 4,096 IDs / ms\nper machine (~4.1M / sec)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0030",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "idsf0032",
      "type": "arrow",
      "x": 912.0,
      "y": 224,
      "width": 0.0,
      "height": 58,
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
      "seed": 20208,
      "version": 1,
      "versionNonce": 20345,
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
          0.0,
          58
        ]
      ],
      "lastCommittedPoint": null,
      "startArrowhead": null,
      "endArrowhead": "arrow",
      "startBinding": {
        "elementId": "idsf0028",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "idsf0030",
        "focus": 0,
        "gap": 4
      }
    },
    {
      "id": "idsf0033",
      "type": "rectangle",
      "x": 30,
      "y": 424,
      "width": 998,
      "height": 92,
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
      "seed": 20482,
      "version": 1,
      "versionNonce": 20619,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "idsf0034",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "idsf0034",
      "type": "text",
      "x": 42,
      "y": 443.8,
      "width": 974,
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
      "seed": 20756,
      "version": 1,
      "versionNonce": 20893,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Bit-Packing Formula:\nID = (timestamp_ms << 22) | (datacenter_id << 17) | (machine_id << 12) | sequence\nWorked example (ts=1000, dc=3, machine=7, seq=12):  4,194,304,000 + 393,216 + 28,672 + 12 = 4,194,725,900",
      "originalText": "Bit-Packing Formula:\nID = (timestamp_ms << 22) | (datacenter_id << 17) | (machine_id << 12) | sequence\nWorked example (ts=1000, dc=3, machine=7, seq=12):  4,194,304,000 + 393,216 + 28,672 + 12 = 4,194,725,900",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "idsf0033",
      "autoResize": true,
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
