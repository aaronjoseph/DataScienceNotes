---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Excalidraw Data

## Text Elements
When a PM Says 'Just Add AI': Engineering Scoping Flow ^scp00001

Validate user value, non-AI baselines, failure tolerance, evals, and unit economics before building. ^scp00002

Gate 1: Problem & Value
What exact user pain are
we solving? What metric
proves it worked? ^scp00004

Gate 2: Need an LLM?
Can SQL, regex, rules,
or classical ML solve it
faster & cheaper? ^scp00006

Gate 3: Risk & Evals
What if it is wrong/slow?
What accuracy bar & eval
dataset define 'good'? ^scp00008

Use Code / Classical ML When:
- Rules are explicit or 100% precision is required
- Latency SLA < 50 ms or tight compute budget
- Simple baseline gets ~90% of the value ^scp00012

Build With an LLM When:
- Unstructured language or reasoning is core
- Users tolerate & can verify imperfect outputs
- Cost, latency, PII privacy & fallbacks work ^scp00014

Always check unit economics: (Cost per request x Daily Volume) + Latency SLA + Privacy / Compliance. ^scp00018

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [
    {
      "id": "scp00001",
      "type": "text",
      "x": 40,
      "y": 14,
      "width": 756,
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
      "seed": 5023,
      "version": 1,
      "versionNonce": 6037,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "When a PM Says 'Just Add AI': Engineering Scoping Flow",
      "originalText": "When a PM Says 'Just Add AI': Engineering Scoping Flow",
      "fontSize": 24,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "scp00002",
      "type": "text",
      "x": 40,
      "y": 54,
      "width": 874,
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
      "seed": 5046,
      "version": 1,
      "versionNonce": 6074,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Validate user value, non-AI baselines, failure tolerance, evals, and unit economics before building.",
      "originalText": "Validate user value, non-AI baselines, failure tolerance, evals, and unit economics before building.",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "scp00003",
      "type": "rectangle",
      "x": 40,
      "y": 108,
      "width": 290,
      "height": 126,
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
      "seed": 5069,
      "version": 1,
      "versionNonce": 6111,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "scp00004",
          "type": "text"
        },
        {
          "id": "scp00009",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "scp00004",
      "type": "text",
      "x": 92.5,
      "y": 138.5,
      "width": 185,
      "height": 65,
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
      "seed": 5092,
      "version": 1,
      "versionNonce": 6148,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Gate 1: Problem & Value\nWhat exact user pain are\nwe solving? What metric\nproves it worked?",
      "originalText": "Gate 1: Problem & Value\nWhat exact user pain are\nwe solving? What metric\nproves it worked?",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "scp00003",
      "lineHeight": 1.25
    },
    {
      "id": "scp00005",
      "type": "rectangle",
      "x": 405,
      "y": 108,
      "width": 290,
      "height": 126,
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
      "seed": 5115,
      "version": 1,
      "versionNonce": 6185,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "scp00006",
          "type": "text"
        },
        {
          "id": "scp00009",
          "type": "arrow"
        },
        {
          "id": "scp00010",
          "type": "arrow"
        },
        {
          "id": "scp00015",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "scp00006",
      "type": "text",
      "x": 457.5,
      "y": 138.5,
      "width": 185,
      "height": 65,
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
      "seed": 5138,
      "version": 1,
      "versionNonce": 6222,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Gate 2: Need an LLM?\nCan SQL, regex, rules,\nor classical ML solve it\nfaster & cheaper?",
      "originalText": "Gate 2: Need an LLM?\nCan SQL, regex, rules,\nor classical ML solve it\nfaster & cheaper?",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "scp00005",
      "lineHeight": 1.25
    },
    {
      "id": "scp00007",
      "type": "rectangle",
      "x": 770,
      "y": 108,
      "width": 290,
      "height": 126,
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
      "seed": 5161,
      "version": 1,
      "versionNonce": 6259,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "scp00008",
          "type": "text"
        },
        {
          "id": "scp00010",
          "type": "arrow"
        },
        {
          "id": "scp00016",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "scp00008",
      "type": "text",
      "x": 819.0,
      "y": 138.5,
      "width": 192,
      "height": 65,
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
      "seed": 5184,
      "version": 1,
      "versionNonce": 6296,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Gate 3: Risk & Evals\nWhat if it is wrong/slow?\nWhat accuracy bar & eval\ndataset define 'good'?",
      "originalText": "Gate 3: Risk & Evals\nWhat if it is wrong/slow?\nWhat accuracy bar & eval\ndataset define 'good'?",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "scp00007",
      "lineHeight": 1.25
    },
    {
      "id": "scp00009",
      "type": "arrow",
      "x": 330,
      "y": 171,
      "width": 75,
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
      "seed": 5207,
      "version": 1,
      "versionNonce": 6333,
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
          75,
          0
        ]
      ],
      "startBinding": {
        "elementId": "scp00003",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "scp00005",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "scp00010",
      "type": "arrow",
      "x": 695,
      "y": 171,
      "width": 75,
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
      "seed": 5230,
      "version": 1,
      "versionNonce": 6370,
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
          75,
          0
        ]
      ],
      "startBinding": {
        "elementId": "scp00005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "scp00007",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "scp00011",
      "type": "rectangle",
      "x": 40,
      "y": 286,
      "width": 480,
      "height": 154,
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
      "seed": 5253,
      "version": 1,
      "versionNonce": 6407,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "scp00012",
          "type": "text"
        },
        {
          "id": "scp00015",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "scp00012",
      "type": "text",
      "x": 89.5,
      "y": 330.5,
      "width": 381,
      "height": 65,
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
      "seed": 5276,
      "version": 1,
      "versionNonce": 6444,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Use Code / Classical ML When:\n- Rules are explicit or 100% precision is required\n- Latency SLA < 50 ms or tight compute budget\n- Simple baseline gets ~90% of the value",
      "originalText": "Use Code / Classical ML When:\n- Rules are explicit or 100% precision is required\n- Latency SLA < 50 ms or tight compute budget\n- Simple baseline gets ~90% of the value",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "scp00011",
      "lineHeight": 1.25
    },
    {
      "id": "scp00013",
      "type": "rectangle",
      "x": 580,
      "y": 286,
      "width": 480,
      "height": 154,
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
      "seed": 5299,
      "version": 1,
      "versionNonce": 6481,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "scp00014",
          "type": "text"
        },
        {
          "id": "scp00016",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "scp00014",
      "type": "text",
      "x": 641.0,
      "y": 330.5,
      "width": 358,
      "height": 65,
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
      "seed": 5322,
      "version": 1,
      "versionNonce": 6518,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Build With an LLM When:\n- Unstructured language or reasoning is core\n- Users tolerate & can verify imperfect outputs\n- Cost, latency, PII privacy & fallbacks work",
      "originalText": "Build With an LLM When:\n- Unstructured language or reasoning is core\n- Users tolerate & can verify imperfect outputs\n- Cost, latency, PII privacy & fallbacks work",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "scp00013",
      "lineHeight": 1.25
    },
    {
      "id": "scp00015",
      "type": "arrow",
      "x": 480,
      "y": 234,
      "width": 120,
      "height": 52,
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
      "seed": 5345,
      "version": 1,
      "versionNonce": 6555,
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
          -120,
          52
        ]
      ],
      "startBinding": {
        "elementId": "scp00005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "scp00011",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "scp00016",
      "type": "arrow",
      "x": 860,
      "y": 234,
      "width": 40,
      "height": 52,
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
      "seed": 5368,
      "version": 1,
      "versionNonce": 6592,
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
          -40,
          52
        ]
      ],
      "startBinding": {
        "elementId": "scp00007",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "scp00013",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "scp00017",
      "type": "rectangle",
      "x": 40,
      "y": 468,
      "width": 1020,
      "height": 58,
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
      "seed": 5391,
      "version": 1,
      "versionNonce": 6629,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "scp00018",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "scp00018",
      "type": "text",
      "x": 171.0,
      "y": 489.0,
      "width": 758,
      "height": 16,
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
      "seed": 5414,
      "version": 1,
      "versionNonce": 6666,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Always check unit economics: (Cost per request x Daily Volume) + Latency SLA + Privacy / Compliance.",
      "originalText": "Always check unit economics: (Cost per request x Daily Volume) + Latency SLA + Privacy / Compliance.",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "scp00017",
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
