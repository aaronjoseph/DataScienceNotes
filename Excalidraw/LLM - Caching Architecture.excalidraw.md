---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Excalidraw Data

## Text Elements
Multi-Layer Caching in LLM Applications ^cch00001

Caching avoids redundant LLM calls — cutting cost, tail latency, and token rate-limit usage. ^cch00002

1. Request Flow With Response & Semantic Cache ^cch00004

User Query
(Repeated or
very similar) ^cch00006

Check Cache
1. Exact Key (Redis)
2. Semantic (Vector) ^cch00008

CACHE HIT -> Return Immediately
~10-50 ms latency | $0 LLM API cost ^cch00010

CACHE MISS -> Call LLM API -> Store in Cache
~1-5 s latency | Full token cost + rate limit ^cch00012

2. Four Layers You Can Cache ^cch00017

Exact Response Cache
Hash(prompt + model)
Zero false hits
For FAQs / templates ^cch00019

Semantic Cache
Embed query -> cosine
>= threshold (0.95)
Watch false hits! ^cch00021

Provider Prompt Cache
Reuse static KV prefix
(system + docs)
Cuts cost & TTFT ^cch00023

Embeddings & Tools
Cache doc vectors &
SQL/API tool outputs
Scope by tenant! ^cch00025

Security warning: Always include tenant_id / user role in cache keys to prevent cross-user data leaks! ^cch00027

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [
    {
      "id": "cch00001",
      "type": "text",
      "x": 40,
      "y": 14,
      "width": 547,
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
      "text": "Multi-Layer Caching in LLM Applications",
      "originalText": "Multi-Layer Caching in LLM Applications",
      "fontSize": 24,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cch00002",
      "type": "text",
      "x": 40,
      "y": 54,
      "width": 804,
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
      "text": "Caching avoids redundant LLM calls \u2014 cutting cost, tail latency, and token rate-limit usage.",
      "originalText": "Caching avoids redundant LLM calls \u2014 cutting cost, tail latency, and token rate-limit usage.",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cch00003",
      "type": "rectangle",
      "x": 40,
      "y": 98,
      "width": 1020,
      "height": 218,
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
      "seed": 5069,
      "version": 1,
      "versionNonce": 6111,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00004",
      "type": "text",
      "x": 60,
      "y": 112,
      "width": 431,
      "height": 20,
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
      "seed": 5092,
      "version": 1,
      "versionNonce": 6148,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "1. Request Flow With Response & Semantic Cache",
      "originalText": "1. Request Flow With Response & Semantic Cache",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cch00005",
      "type": "rectangle",
      "x": 60,
      "y": 166,
      "width": 170,
      "height": 96,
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
      "seed": 5115,
      "version": 1,
      "versionNonce": 6185,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cch00006",
          "type": "text"
        },
        {
          "id": "cch00013",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00006",
      "type": "text",
      "x": 90.0,
      "y": 188.0,
      "width": 110,
      "height": 52,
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
      "text": "User Query\n(Repeated or\nvery similar)",
      "originalText": "User Query\n(Repeated or\nvery similar)",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cch00005",
      "lineHeight": 1.25
    },
    {
      "id": "cch00007",
      "type": "rectangle",
      "x": 290,
      "y": 166,
      "width": 210,
      "height": 96,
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
      "seed": 5161,
      "version": 1,
      "versionNonce": 6259,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cch00008",
          "type": "text"
        },
        {
          "id": "cch00013",
          "type": "arrow"
        },
        {
          "id": "cch00014",
          "type": "arrow"
        },
        {
          "id": "cch00015",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00008",
      "type": "text",
      "x": 317.5,
      "y": 189.5,
      "width": 155,
      "height": 49,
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
      "text": "Check Cache\n1. Exact Key (Redis)\n2. Semantic (Vector)",
      "originalText": "Check Cache\n1. Exact Key (Redis)\n2. Semantic (Vector)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cch00007",
      "lineHeight": 1.25
    },
    {
      "id": "cch00009",
      "type": "rectangle",
      "x": 570,
      "y": 140,
      "width": 466,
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
      "seed": 5207,
      "version": 1,
      "versionNonce": 6333,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cch00010",
          "type": "text"
        },
        {
          "id": "cch00014",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00010",
      "type": "text",
      "x": 659.0,
      "y": 155.5,
      "width": 288,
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
      "seed": 5230,
      "version": 1,
      "versionNonce": 6370,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "CACHE HIT -> Return Immediately\n~10-50 ms latency | $0 LLM API cost",
      "originalText": "CACHE HIT -> Return Immediately\n~10-50 ms latency | $0 LLM API cost",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cch00009",
      "lineHeight": 1.25
    },
    {
      "id": "cch00011",
      "type": "rectangle",
      "x": 570,
      "y": 228,
      "width": 466,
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
      "seed": 5253,
      "version": 1,
      "versionNonce": 6407,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cch00012",
          "type": "text"
        },
        {
          "id": "cch00015",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00012",
      "type": "text",
      "x": 618.5,
      "y": 243.5,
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
      "seed": 5276,
      "version": 1,
      "versionNonce": 6444,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "CACHE MISS -> Call LLM API -> Store in Cache\n~1-5 s latency | Full token cost + rate limit",
      "originalText": "CACHE MISS -> Call LLM API -> Store in Cache\n~1-5 s latency | Full token cost + rate limit",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cch00011",
      "lineHeight": 1.25
    },
    {
      "id": "cch00013",
      "type": "arrow",
      "x": 230,
      "y": 214,
      "width": 60,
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
      "seed": 5299,
      "version": 1,
      "versionNonce": 6481,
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
          60,
          0
        ]
      ],
      "startBinding": {
        "elementId": "cch00005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "cch00007",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "cch00014",
      "type": "arrow",
      "x": 500,
      "y": 194,
      "width": 70,
      "height": 21,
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
      "seed": 5322,
      "version": 1,
      "versionNonce": 6518,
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
          70,
          -21
        ]
      ],
      "startBinding": {
        "elementId": "cch00007",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "cch00009",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "cch00015",
      "type": "arrow",
      "x": 500,
      "y": 234,
      "width": 70,
      "height": 27,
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
          70,
          27
        ]
      ],
      "startBinding": {
        "elementId": "cch00007",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "cch00011",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "cch00016",
      "type": "rectangle",
      "x": 40,
      "y": 340,
      "width": 1020,
      "height": 184,
      "angle": 0,
      "strokeColor": "#6741d9",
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
      "seed": 5368,
      "version": 1,
      "versionNonce": 6592,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00017",
      "type": "text",
      "x": 60,
      "y": 354,
      "width": 264,
      "height": 20,
      "angle": 0,
      "strokeColor": "#6741d9",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "roundness": null,
      "seed": 5391,
      "version": 1,
      "versionNonce": 6629,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "2. Four Layers You Can Cache",
      "originalText": "2. Four Layers You Can Cache",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "cch00018",
      "type": "rectangle",
      "x": 60,
      "y": 396,
      "width": 228,
      "height": 106,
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
      "seed": 5414,
      "version": 1,
      "versionNonce": 6666,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cch00019",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00019",
      "type": "text",
      "x": 102.5,
      "y": 419.0,
      "width": 143,
      "height": 60,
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
      "seed": 5437,
      "version": 1,
      "versionNonce": 6703,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Exact Response Cache\nHash(prompt + model)\nZero false hits\nFor FAQs / templates",
      "originalText": "Exact Response Cache\nHash(prompt + model)\nZero false hits\nFor FAQs / templates",
      "fontSize": 12,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cch00018",
      "lineHeight": 1.25
    },
    {
      "id": "cch00020",
      "type": "rectangle",
      "x": 311,
      "y": 396,
      "width": 228,
      "height": 106,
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
      "seed": 5460,
      "version": 1,
      "versionNonce": 6740,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cch00021",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00021",
      "type": "text",
      "x": 350.0,
      "y": 419.0,
      "width": 150,
      "height": 60,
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
      "seed": 5483,
      "version": 1,
      "versionNonce": 6777,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Semantic Cache\nEmbed query -> cosine\n>= threshold (0.95)\nWatch false hits!",
      "originalText": "Semantic Cache\nEmbed query -> cosine\n>= threshold (0.95)\nWatch false hits!",
      "fontSize": 12,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cch00020",
      "lineHeight": 1.25
    },
    {
      "id": "cch00022",
      "type": "rectangle",
      "x": 562,
      "y": 396,
      "width": 228,
      "height": 106,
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
      "seed": 5506,
      "version": 1,
      "versionNonce": 6814,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cch00023",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00023",
      "type": "text",
      "x": 597.5,
      "y": 419.0,
      "width": 157,
      "height": 60,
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
      "seed": 5529,
      "version": 1,
      "versionNonce": 6851,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Provider Prompt Cache\nReuse static KV prefix\n(system + docs)\nCuts cost & TTFT",
      "originalText": "Provider Prompt Cache\nReuse static KV prefix\n(system + docs)\nCuts cost & TTFT",
      "fontSize": 12,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cch00022",
      "lineHeight": 1.25
    },
    {
      "id": "cch00024",
      "type": "rectangle",
      "x": 812,
      "y": 396,
      "width": 228,
      "height": 106,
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
      "seed": 5552,
      "version": 1,
      "versionNonce": 6888,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cch00025",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00025",
      "type": "text",
      "x": 854.5,
      "y": 419.0,
      "width": 143,
      "height": 60,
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
      "seed": 5575,
      "version": 1,
      "versionNonce": 6925,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Embeddings & Tools\nCache doc vectors &\nSQL/API tool outputs\nScope by tenant!",
      "originalText": "Embeddings & Tools\nCache doc vectors &\nSQL/API tool outputs\nScope by tenant!",
      "fontSize": 12,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cch00024",
      "lineHeight": 1.25
    },
    {
      "id": "cch00026",
      "type": "rectangle",
      "x": 40,
      "y": 548,
      "width": 1020,
      "height": 58,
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
      "seed": 5598,
      "version": 1,
      "versionNonce": 6962,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "cch00027",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "cch00027",
      "type": "text",
      "x": 163.5,
      "y": 569.0,
      "width": 773,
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
      "seed": 5621,
      "version": 1,
      "versionNonce": 6999,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Security warning: Always include tenant_id / user role in cache keys to prevent cross-user data leaks!",
      "originalText": "Security warning: Always include tenant_id / user role in cache keys to prevent cross-user data leaks!",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "cch00026",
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
