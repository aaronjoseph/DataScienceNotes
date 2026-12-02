---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Excalidraw Data

## Text Elements
LLM Guardrails & Privacy Defense-in-Depth Pipeline ^grd00001

Filter untrusted inputs before calling third-party APIs and validate outputs before returning. ^grd00002

Request & Response Safety Pipeline ^grd00004

User Input
(Untrusted
text / files) ^grd00006

Input Guardrails
- PII Redaction
- Prompt Injection
- Topic & Size Caps ^grd00008

Third-Party
LLM API
(Zero-retention
enterprise DPA) ^grd00010

Output Guardrails
- Grounding & Citation Check
- Toxicity / Policy Filter
- Schema & Secret Scrub ^grd00012

Third-Party LLM Privacy Risks ^grd00017

- Leaking PII (SSN, emails, keys) or secrets
- Prompts logged or used for model training
- Fix: Redact PII + zero-retention enterprise DPA ^grd00019

Guardrail Design Realities ^grd00021

- Guardrails cut risk — never 100% foolproof
- Run fast regex/rules first; watch latency
- Enforce tool AuthZ in code, not prompts ^grd00023

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [
    {
      "id": "grd00001",
      "type": "text",
      "x": 40,
      "y": 14,
      "width": 700,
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
      "text": "LLM Guardrails & Privacy Defense-in-Depth Pipeline",
      "originalText": "LLM Guardrails & Privacy Defense-in-Depth Pipeline",
      "fontSize": 24,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "grd00002",
      "type": "text",
      "x": 40,
      "y": 54,
      "width": 822,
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
      "text": "Filter untrusted inputs before calling third-party APIs and validate outputs before returning.",
      "originalText": "Filter untrusted inputs before calling third-party APIs and validate outputs before returning.",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "grd00003",
      "type": "rectangle",
      "x": 40,
      "y": 102,
      "width": 1020,
      "height": 232,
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
      "id": "grd00004",
      "type": "text",
      "x": 60,
      "y": 118,
      "width": 320,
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
      "text": "Request & Response Safety Pipeline",
      "originalText": "Request & Response Safety Pipeline",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "grd00005",
      "type": "rectangle",
      "x": 60,
      "y": 166,
      "width": 150,
      "height": 134,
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
          "id": "grd00006",
          "type": "text"
        },
        {
          "id": "grd00013",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "grd00006",
      "type": "text",
      "x": 84.0,
      "y": 208.5,
      "width": 102,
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
      "seed": 5138,
      "version": 1,
      "versionNonce": 6222,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "User Input\n(Untrusted\ntext / files)",
      "originalText": "User Input\n(Untrusted\ntext / files)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "grd00005",
      "lineHeight": 1.25
    },
    {
      "id": "grd00007",
      "type": "rectangle",
      "x": 258,
      "y": 166,
      "width": 220,
      "height": 134,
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
          "id": "grd00008",
          "type": "text"
        },
        {
          "id": "grd00013",
          "type": "arrow"
        },
        {
          "id": "grd00014",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "grd00008",
      "type": "text",
      "x": 294.5,
      "y": 200.5,
      "width": 147,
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
      "text": "Input Guardrails\n- PII Redaction\n- Prompt Injection\n- Topic & Size Caps",
      "originalText": "Input Guardrails\n- PII Redaction\n- Prompt Injection\n- Topic & Size Caps",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "grd00007",
      "lineHeight": 1.25
    },
    {
      "id": "grd00009",
      "type": "rectangle",
      "x": 526,
      "y": 166,
      "width": 180,
      "height": 134,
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
      "seed": 5207,
      "version": 1,
      "versionNonce": 6333,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "grd00010",
          "type": "text"
        },
        {
          "id": "grd00014",
          "type": "arrow"
        },
        {
          "id": "grd00015",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "grd00010",
      "type": "text",
      "x": 557.5,
      "y": 200.5,
      "width": 117,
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
      "seed": 5230,
      "version": 1,
      "versionNonce": 6370,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Third-Party\nLLM API\n(Zero-retention\nenterprise DPA)",
      "originalText": "Third-Party\nLLM API\n(Zero-retention\nenterprise DPA)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "grd00009",
      "lineHeight": 1.25
    },
    {
      "id": "grd00011",
      "type": "rectangle",
      "x": 754,
      "y": 166,
      "width": 286,
      "height": 134,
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
      "seed": 5253,
      "version": 1,
      "versionNonce": 6407,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "grd00012",
          "type": "text"
        },
        {
          "id": "grd00015",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "grd00012",
      "type": "text",
      "x": 789.5,
      "y": 200.5,
      "width": 215,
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
      "text": "Output Guardrails\n- Grounding & Citation Check\n- Toxicity / Policy Filter\n- Schema & Secret Scrub",
      "originalText": "Output Guardrails\n- Grounding & Citation Check\n- Toxicity / Policy Filter\n- Schema & Secret Scrub",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "grd00011",
      "lineHeight": 1.25
    },
    {
      "id": "grd00013",
      "type": "arrow",
      "x": 210,
      "y": 233,
      "width": 48,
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
          48,
          0
        ]
      ],
      "startBinding": {
        "elementId": "grd00005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "grd00007",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "grd00014",
      "type": "arrow",
      "x": 478,
      "y": 233,
      "width": 48,
      "height": 0,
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
          48,
          0
        ]
      ],
      "startBinding": {
        "elementId": "grd00007",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "grd00009",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "grd00015",
      "type": "arrow",
      "x": 706,
      "y": 233,
      "width": 48,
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
          48,
          0
        ]
      ],
      "startBinding": {
        "elementId": "grd00009",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "grd00011",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "grd00016",
      "type": "rectangle",
      "x": 40,
      "y": 360,
      "width": 495,
      "height": 168,
      "angle": 0,
      "strokeColor": "#e03131",
      "backgroundColor": "#fff5f5",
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
      "id": "grd00017",
      "type": "text",
      "x": 60,
      "y": 376,
      "width": 273,
      "height": 20,
      "angle": 0,
      "strokeColor": "#c92a2a",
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
      "text": "Third-Party LLM Privacy Risks",
      "originalText": "Third-Party LLM Privacy Risks",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "grd00018",
      "type": "rectangle",
      "x": 60,
      "y": 414,
      "width": 455,
      "height": 94,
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
      "seed": 5414,
      "version": 1,
      "versionNonce": 6666,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "grd00019",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "grd00019",
      "type": "text",
      "x": 101.0,
      "y": 436.5,
      "width": 373,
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
      "seed": 5437,
      "version": 1,
      "versionNonce": 6703,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "- Leaking PII (SSN, emails, keys) or secrets\n- Prompts logged or used for model training\n- Fix: Redact PII + zero-retention enterprise DPA",
      "originalText": "- Leaking PII (SSN, emails, keys) or secrets\n- Prompts logged or used for model training\n- Fix: Redact PII + zero-retention enterprise DPA",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "grd00018",
      "lineHeight": 1.25
    },
    {
      "id": "grd00020",
      "type": "rectangle",
      "x": 565,
      "y": 360,
      "width": 495,
      "height": 168,
      "angle": 0,
      "strokeColor": "#6741d9",
      "backgroundColor": "#f3f0ff",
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
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "grd00021",
      "type": "text",
      "x": 585,
      "y": 376,
      "width": 245,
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
      "seed": 5483,
      "version": 1,
      "versionNonce": 6777,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Guardrail Design Realities",
      "originalText": "Guardrail Design Realities",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "grd00022",
      "type": "rectangle",
      "x": 585,
      "y": 414,
      "width": 455,
      "height": 94,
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
          "id": "grd00023",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "grd00023",
      "type": "text",
      "x": 644.5,
      "y": 436.5,
      "width": 336,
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
      "seed": 5529,
      "version": 1,
      "versionNonce": 6851,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "- Guardrails cut risk \u2014 never 100% foolproof\n- Run fast regex/rules first; watch latency\n- Enforce tool AuthZ in code, not prompts",
      "originalText": "- Guardrails cut risk \u2014 never 100% foolproof\n- Run fast regex/rules first; watch latency\n- Enforce tool AuthZ in code, not prompts",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "grd00022",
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
