---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Excalidraw Data

## Text Elements
LLM Hallucination: Why It Happens & How Grounding Fixes It ^hal00001

LLMs predict likely next tokens — they have no built-in truth verifier. ^hal00002

1. Ungrounded LLM Call (Hallucination Risk) ^hal00004

User Prompt
'Who is CEO of
Acme Corp (2026)?' ^hal00006

LLM (Next-Token Predictor)
Guesses plausible-sounding
pattern from weights ^hal00008

Confident Wrong Output
'Jane Doe has been CEO since 2021'
(Fabricated — no fact check!) ^hal00010

2. Grounded Pipeline (RAG + Tools + Abstention) ^hal00014

User Prompt
+ System Rule:
'If unsure,
say I don't know' ^hal00016

Grounding Layer
- RAG (verified docs)
- Tool calls (SQL / API)
- Citation checks ^hal00018

LLM
Answers ONLY
from supplied
evidence ^hal00020

Safe Output
Cited fact OR
'I don't know'
(Abstention) ^hal00022

Rule of thumb: Never rely on model weights alone for mutable, private, or high-stakes facts. ^hal00027

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [
    {
      "id": "hal00001",
      "type": "text",
      "x": 40,
      "y": 14,
      "width": 811,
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
      "text": "LLM Hallucination: Why It Happens & How Grounding Fixes It",
      "originalText": "LLM Hallucination: Why It Happens & How Grounding Fixes It",
      "fontSize": 24,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "hal00002",
      "type": "text",
      "x": 40,
      "y": 54,
      "width": 622,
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
      "text": "LLMs predict likely next tokens \u2014 they have no built-in truth verifier.",
      "originalText": "LLMs predict likely next tokens \u2014 they have no built-in truth verifier.",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "hal00003",
      "type": "rectangle",
      "x": 40,
      "y": 98,
      "width": 1020,
      "height": 176,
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
      "id": "hal00004",
      "type": "text",
      "x": 60,
      "y": 112,
      "width": 403,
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
      "seed": 5092,
      "version": 1,
      "versionNonce": 6148,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "1. Ungrounded LLM Call (Hallucination Risk)",
      "originalText": "1. Ungrounded LLM Call (Hallucination Risk)",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "hal00005",
      "type": "rectangle",
      "x": 60,
      "y": 152,
      "width": 230,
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
          "id": "hal00006",
          "type": "text"
        },
        {
          "id": "hal00011",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "hal00006",
      "type": "text",
      "x": 100.0,
      "y": 174.0,
      "width": 150,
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
      "text": "User Prompt\n'Who is CEO of\nAcme Corp (2026)?'",
      "originalText": "User Prompt\n'Who is CEO of\nAcme Corp (2026)?'",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "hal00005",
      "lineHeight": 1.25
    },
    {
      "id": "hal00007",
      "type": "rectangle",
      "x": 350,
      "y": 152,
      "width": 270,
      "height": 96,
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
          "id": "hal00008",
          "type": "text"
        },
        {
          "id": "hal00011",
          "type": "arrow"
        },
        {
          "id": "hal00012",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "hal00008",
      "type": "text",
      "x": 377.5,
      "y": 174.0,
      "width": 215,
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
      "seed": 5184,
      "version": 1,
      "versionNonce": 6296,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "LLM (Next-Token Predictor)\nGuesses plausible-sounding\npattern from weights",
      "originalText": "LLM (Next-Token Predictor)\nGuesses plausible-sounding\npattern from weights",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "hal00007",
      "lineHeight": 1.25
    },
    {
      "id": "hal00009",
      "type": "rectangle",
      "x": 680,
      "y": 152,
      "width": 360,
      "height": 96,
      "angle": 0,
      "strokeColor": "#c92a2a",
      "backgroundColor": "#ffc9c9",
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
          "id": "hal00010",
          "type": "text"
        },
        {
          "id": "hal00012",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "hal00010",
      "type": "text",
      "x": 720.0,
      "y": 174.0,
      "width": 280,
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
      "seed": 5230,
      "version": 1,
      "versionNonce": 6370,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Confident Wrong Output\n'Jane Doe has been CEO since 2021'\n(Fabricated \u2014 no fact check!)",
      "originalText": "Confident Wrong Output\n'Jane Doe has been CEO since 2021'\n(Fabricated \u2014 no fact check!)",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "hal00009",
      "lineHeight": 1.25
    },
    {
      "id": "hal00011",
      "type": "arrow",
      "x": 290,
      "y": 200,
      "width": 60,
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
      "seed": 5253,
      "version": 1,
      "versionNonce": 6407,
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
        "elementId": "hal00005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "hal00007",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "hal00012",
      "type": "arrow",
      "x": 620,
      "y": 200,
      "width": 60,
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
      "seed": 5276,
      "version": 1,
      "versionNonce": 6444,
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
        "elementId": "hal00007",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "hal00009",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "hal00013",
      "type": "rectangle",
      "x": 40,
      "y": 298,
      "width": 1020,
      "height": 224,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "#f4fce3",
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
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "hal00014",
      "type": "text",
      "x": 60,
      "y": 312,
      "width": 440,
      "height": 20,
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
      "seed": 5322,
      "version": 1,
      "versionNonce": 6518,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "2. Grounded Pipeline (RAG + Tools + Abstention)",
      "originalText": "2. Grounded Pipeline (RAG + Tools + Abstention)",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "hal00015",
      "type": "rectangle",
      "x": 60,
      "y": 354,
      "width": 180,
      "height": 136,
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
      "seed": 5345,
      "version": 1,
      "versionNonce": 6555,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "hal00016",
          "type": "text"
        },
        {
          "id": "hal00023",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "hal00016",
      "type": "text",
      "x": 84.0,
      "y": 389.5,
      "width": 132,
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
      "seed": 5368,
      "version": 1,
      "versionNonce": 6592,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "User Prompt\n+ System Rule:\n'If unsure,\nsay I don't know'",
      "originalText": "User Prompt\n+ System Rule:\n'If unsure,\nsay I don't know'",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "hal00015",
      "lineHeight": 1.25
    },
    {
      "id": "hal00017",
      "type": "rectangle",
      "x": 292,
      "y": 354,
      "width": 240,
      "height": 136,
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
      "seed": 5391,
      "version": 1,
      "versionNonce": 6629,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "hal00018",
          "type": "text"
        },
        {
          "id": "hal00023",
          "type": "arrow"
        },
        {
          "id": "hal00024",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "hal00018",
      "type": "text",
      "x": 319.5,
      "y": 389.5,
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
      "seed": 5414,
      "version": 1,
      "versionNonce": 6666,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Grounding Layer\n- RAG (verified docs)\n- Tool calls (SQL / API)\n- Citation checks",
      "originalText": "Grounding Layer\n- RAG (verified docs)\n- Tool calls (SQL / API)\n- Citation checks",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "hal00017",
      "lineHeight": 1.25
    },
    {
      "id": "hal00019",
      "type": "rectangle",
      "x": 584,
      "y": 354,
      "width": 180,
      "height": 136,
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
      "seed": 5437,
      "version": 1,
      "versionNonce": 6703,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "hal00020",
          "type": "text"
        },
        {
          "id": "hal00024",
          "type": "arrow"
        },
        {
          "id": "hal00025",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "hal00020",
      "type": "text",
      "x": 623.0,
      "y": 389.5,
      "width": 102,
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
      "seed": 5460,
      "version": 1,
      "versionNonce": 6740,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "LLM\nAnswers ONLY\nfrom supplied\nevidence",
      "originalText": "LLM\nAnswers ONLY\nfrom supplied\nevidence",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "hal00019",
      "lineHeight": 1.25
    },
    {
      "id": "hal00021",
      "type": "rectangle",
      "x": 816,
      "y": 354,
      "width": 224,
      "height": 136,
      "angle": 0,
      "strokeColor": "#2b8a3e",
      "backgroundColor": "#b2f2bb",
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
      "seed": 5483,
      "version": 1,
      "versionNonce": 6777,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "hal00022",
          "type": "text"
        },
        {
          "id": "hal00025",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "hal00022",
      "type": "text",
      "x": 873.0,
      "y": 389.5,
      "width": 110,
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
      "seed": 5506,
      "version": 1,
      "versionNonce": 6814,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Safe Output\nCited fact OR\n'I don't know'\n(Abstention)",
      "originalText": "Safe Output\nCited fact OR\n'I don't know'\n(Abstention)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "hal00021",
      "lineHeight": 1.25
    },
    {
      "id": "hal00023",
      "type": "arrow",
      "x": 240,
      "y": 422,
      "width": 52,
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
      "seed": 5529,
      "version": 1,
      "versionNonce": 6851,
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
          52,
          0
        ]
      ],
      "startBinding": {
        "elementId": "hal00015",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "hal00017",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "hal00024",
      "type": "arrow",
      "x": 532,
      "y": 422,
      "width": 52,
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
      "seed": 5552,
      "version": 1,
      "versionNonce": 6888,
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
          52,
          0
        ]
      ],
      "startBinding": {
        "elementId": "hal00017",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "hal00019",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "hal00025",
      "type": "arrow",
      "x": 764,
      "y": 422,
      "width": 52,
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
      "seed": 5575,
      "version": 1,
      "versionNonce": 6925,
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
          52,
          0
        ]
      ],
      "startBinding": {
        "elementId": "hal00019",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "hal00021",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "hal00026",
      "type": "rectangle",
      "x": 40,
      "y": 548,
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
      "seed": 5598,
      "version": 1,
      "versionNonce": 6962,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "hal00027",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "hal00027",
      "type": "text",
      "x": 174.5,
      "y": 568.0,
      "width": 751,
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
      "seed": 5621,
      "version": 1,
      "versionNonce": 6999,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Rule of thumb: Never rely on model weights alone for mutable, private, or high-stakes facts.",
      "originalText": "Rule of thumb: Never rely on model weights alone for mutable, private, or high-stakes facts.",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "hal00026",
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
