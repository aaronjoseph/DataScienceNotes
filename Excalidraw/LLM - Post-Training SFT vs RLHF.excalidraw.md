---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Excalidraw Data

## Text Elements
LLM Post-Training (SFT vs. RLHF) & When to Use RAG Instead ^sft00001

SFT teaches format and behavior; RLHF/DPO aligns preferences; RAG injects fresh facts. ^sft00002

1. Three Stages of Building an Aligned LLM ^sft00004

1. Pretraining (Base Model)
Next-token prediction on
trillions of tokens
(Knows language & world) ^sft00006

2. SFT (Supervised Fine-Tuning)
Human-written (prompt, answer)
pairs -> learns 'what to say'
(Format, tone, instructions) ^sft00008

3. RLHF / DPO (Alignment)
Human rankings (A > B) +
Reward / preference loss
Learns 'what is better' ^sft00010

When to Fine-Tune (Behavior & Style) ^sft00014

- Enforce strict schema, tone, or jargon
- Distill a large model into a faster one
- Teach consistent task format at scale
- Poor fit for changing private facts ^sft00016

When to Use RAG (Knowledge & Freshness) ^sft00018

- Need fresh, private, or per-user data
- Require source citations & auditability
- Enforce document access permissions
- Update facts fast without retraining ^sft00020

Production pattern: Start with Prompting + RAG for facts; add SFT/DPO later for style, latency, or cost. ^sft00022

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [
    {
      "id": "sft00001",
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
      "text": "LLM Post-Training (SFT vs. RLHF) & When to Use RAG Instead",
      "originalText": "LLM Post-Training (SFT vs. RLHF) & When to Use RAG Instead",
      "fontSize": 24,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "sft00002",
      "type": "text",
      "x": 40,
      "y": 54,
      "width": 752,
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
      "text": "SFT teaches format and behavior; RLHF/DPO aligns preferences; RAG injects fresh facts.",
      "originalText": "SFT teaches format and behavior; RLHF/DPO aligns preferences; RAG injects fresh facts.",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "sft00003",
      "type": "rectangle",
      "x": 40,
      "y": 98,
      "width": 1020,
      "height": 182,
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
      "id": "sft00004",
      "type": "text",
      "x": 60,
      "y": 112,
      "width": 394,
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
      "text": "1. Three Stages of Building an Aligned LLM",
      "originalText": "1. Three Stages of Building an Aligned LLM",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "sft00005",
      "type": "rectangle",
      "x": 60,
      "y": 152,
      "width": 270,
      "height": 104,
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
          "id": "sft00006",
          "type": "text"
        },
        {
          "id": "sft00011",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "sft00006",
      "type": "text",
      "x": 91.0,
      "y": 171.5,
      "width": 208,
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
      "text": "1. Pretraining (Base Model)\nNext-token prediction on\ntrillions of tokens\n(Knows language & world)",
      "originalText": "1. Pretraining (Base Model)\nNext-token prediction on\ntrillions of tokens\n(Knows language & world)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "sft00005",
      "lineHeight": 1.25
    },
    {
      "id": "sft00007",
      "type": "rectangle",
      "x": 395,
      "y": 152,
      "width": 290,
      "height": 104,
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
          "id": "sft00008",
          "type": "text"
        },
        {
          "id": "sft00011",
          "type": "arrow"
        },
        {
          "id": "sft00012",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "sft00008",
      "type": "text",
      "x": 421.0,
      "y": 171.5,
      "width": 238,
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
      "text": "2. SFT (Supervised Fine-Tuning)\nHuman-written (prompt, answer)\npairs -> learns 'what to say'\n(Format, tone, instructions)",
      "originalText": "2. SFT (Supervised Fine-Tuning)\nHuman-written (prompt, answer)\npairs -> learns 'what to say'\n(Format, tone, instructions)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "sft00007",
      "lineHeight": 1.25
    },
    {
      "id": "sft00009",
      "type": "rectangle",
      "x": 750,
      "y": 152,
      "width": 290,
      "height": 104,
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
          "id": "sft00010",
          "type": "text"
        },
        {
          "id": "sft00012",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "sft00010",
      "type": "text",
      "x": 799.0,
      "y": 171.5,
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
      "seed": 5230,
      "version": 1,
      "versionNonce": 6370,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "3. RLHF / DPO (Alignment)\nHuman rankings (A > B) +\nReward / preference loss\nLearns 'what is better'",
      "originalText": "3. RLHF / DPO (Alignment)\nHuman rankings (A > B) +\nReward / preference loss\nLearns 'what is better'",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "sft00009",
      "lineHeight": 1.25
    },
    {
      "id": "sft00011",
      "type": "arrow",
      "x": 330,
      "y": 204,
      "width": 65,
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
          65,
          0
        ]
      ],
      "startBinding": {
        "elementId": "sft00005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "sft00007",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "sft00012",
      "type": "arrow",
      "x": 685,
      "y": 204,
      "width": 65,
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
          65,
          0
        ]
      ],
      "startBinding": {
        "elementId": "sft00007",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "sft00009",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "sft00013",
      "type": "rectangle",
      "x": 40,
      "y": 304,
      "width": 495,
      "height": 212,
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
      "id": "sft00014",
      "type": "text",
      "x": 60,
      "y": 320,
      "width": 338,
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
      "seed": 5322,
      "version": 1,
      "versionNonce": 6518,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "When to Fine-Tune (Behavior & Style)",
      "originalText": "When to Fine-Tune (Behavior & Style)",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "sft00015",
      "type": "rectangle",
      "x": 60,
      "y": 360,
      "width": 455,
      "height": 134,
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
      "seed": 5345,
      "version": 1,
      "versionNonce": 6555,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "sft00016",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "sft00016",
      "type": "text",
      "x": 131.0,
      "y": 394.5,
      "width": 313,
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
      "text": "- Enforce strict schema, tone, or jargon\n- Distill a large model into a faster one\n- Teach consistent task format at scale\n- Poor fit for changing private facts",
      "originalText": "- Enforce strict schema, tone, or jargon\n- Distill a large model into a faster one\n- Teach consistent task format at scale\n- Poor fit for changing private facts",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "sft00015",
      "lineHeight": 1.25
    },
    {
      "id": "sft00017",
      "type": "rectangle",
      "x": 565,
      "y": 304,
      "width": 495,
      "height": 212,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "#ebfbee",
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
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "sft00018",
      "type": "text",
      "x": 585,
      "y": 320,
      "width": 366,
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
      "seed": 5414,
      "version": 1,
      "versionNonce": 6666,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "When to Use RAG (Knowledge & Freshness)",
      "originalText": "When to Use RAG (Knowledge & Freshness)",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "sft00019",
      "type": "rectangle",
      "x": 585,
      "y": 360,
      "width": 455,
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
      "seed": 5437,
      "version": 1,
      "versionNonce": 6703,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "sft00020",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "sft00020",
      "type": "text",
      "x": 656.0,
      "y": 394.5,
      "width": 313,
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
      "text": "- Need fresh, private, or per-user data\n- Require source citations & auditability\n- Enforce document access permissions\n- Update facts fast without retraining",
      "originalText": "- Need fresh, private, or per-user data\n- Require source citations & auditability\n- Enforce document access permissions\n- Update facts fast without retraining",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "sft00019",
      "lineHeight": 1.25
    },
    {
      "id": "sft00021",
      "type": "rectangle",
      "x": 40,
      "y": 540,
      "width": 1020,
      "height": 58,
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
      "seed": 5483,
      "version": 1,
      "versionNonce": 6777,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "sft00022",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "sft00022",
      "type": "text",
      "x": 156.0,
      "y": 561.0,
      "width": 788,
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
      "seed": 5506,
      "version": 1,
      "versionNonce": 6814,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Production pattern: Start with Prompting + RAG for facts; add SFT/DPO later for style, latency, or cost.",
      "originalText": "Production pattern: Start with Prompting + RAG for facts; add SFT/DPO later for style, latency, or cost.",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "sft00021",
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
