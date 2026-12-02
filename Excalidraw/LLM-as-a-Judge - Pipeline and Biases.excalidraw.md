---

excalidraw-plugin: parsed
tags: [excalidraw, ai-engineering, search-eng]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==
You can decompress Drawing data with the command palette: 'Decompress current Excalidraw JSON'. For more info check in plugin settings under 'Open in EXCALIDRAW'

# Excalidraw Data

## Text Elements

LLM-as-a-Judge: Production Evaluation Pipeline, Systematic Biases & Statistical Calibration ^jdg00002

1. Candidate Trace Input
Query + Retrieved Chunks
+ Output A (or Pair A, B) ^jdg00004

2. Deterministic Gates First
Schema, Regex, Citation IDs
(Zero LLM cost; < 10 ms) ^jdg00006

3. Judge Paradigm Selection
Pointwise CoT | Swapped Pairwise
| RAGAS Claim NLI Decomposition ^jdg00008

4. Calibrated Gate
Cohen kappa >= 0.70
Rogan-Gladen Debias ^jdg00010

Five Systematic Judge Biases & Mandatory Mitigations ^jdg00015

1. Position Bias: Favors first (or second) slot in pairwise prompt
Fix: Dual-pass swap (A,B) and (B,A); count inconsistent flips as Tie ^jdg00017

2. Verbosity Bias: Prefers padded prose over terse accuracy
Fix: Enforce explicit conciseness rubric + atomic claim precision ^jdg00020

3. Self-Enhancement: Prefers outputs matching judge family style
Fix: Evaluate with cross-family judge or multi-model jury ^jdg00023

4. Format / Sycophancy: Rewards Markdown polish or pleasing tone
Fix: Strip decorative formatting; require NLI context support ^jdg00026

5. Math / Logic Gap: Approves fluent prose with wrong arithmetic
Fix: Run deterministic Python / verifier tools before calling judge ^jdg00029

Statistical Calibration Loop & CI Operational Rules ^jdg00032

Step A: Stratified Human Golden Set (N = 150-300 traces)
Include tricky boundary cases, abstentions & prompt injections;
compute Cohen kappa (target >= 0.70 before CI automation). ^jdg00034

Step B: Confusion Matrix (Sensitivity & Specificity)
Measure Judge TPR & TNR vs. human labels; binary sub-rubrics
outperform coarse 1-10 scales on auditability. ^jdg00036

Step C: Rogan-Gladen True Pass (when TPR + TNR > 1)
theta_hat = (p_obs + TNR - 1) / (TPR + TNR - 1)
Never mistake raw judge rate p_obs for true quality. ^jdg00038

Step D: Production Hygiene
Pin exact judge model snapshot + temp = 0.0; emit CoT reasoning
BEFORE score token; audit weekly production human sample. ^jdg00040

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [
    {
      "id": "jdg00001",
      "type": "rectangle",
      "x": 40,
      "y": 20,
      "width": 1260,
      "height": 52,
      "angle": 0,
      "strokeColor": "#1e3a8a",
      "backgroundColor": "#1e3a8a",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 46,
      "version": 1,
      "versionNonce": 51,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00002",
          "type": "text"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00002",
      "type": "text",
      "x": 50,
      "y": 34.75,
      "width": 1240,
      "height": 22.5,
      "angle": 0,
      "strokeColor": "#ffffff",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 60,
      "version": 1,
      "versionNonce": 69,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "LLM-as-a-Judge: Production Evaluation Pipeline, Systematic Biases & Statistical Calibration",
      "fontSize": 18,
      "fontFamily": 2,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "jdg00001",
      "originalText": "LLM-as-a-Judge: Production Evaluation Pipeline, Systematic Biases & Statistical Calibration",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00003",
      "type": "rectangle",
      "x": 40,
      "y": 100,
      "width": 260,
      "height": 96,
      "angle": 0,
      "strokeColor": "#1d4ed8",
      "backgroundColor": "#eff6ff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 72,
      "version": 1,
      "versionNonce": 85,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00004",
          "type": "text"
        },
        {
          "id": "jdg00011",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00004",
      "type": "text",
      "x": 50,
      "y": 121.75,
      "width": 240,
      "height": 52.5,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 98,
      "version": 1,
      "versionNonce": 115,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "1. Candidate Trace Input\nQuery + Retrieved Chunks\n+ Output A (or Pair A, B)",
      "fontSize": 14,
      "fontFamily": 2,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "jdg00003",
      "originalText": "1. Candidate Trace Input\nQuery + Retrieved Chunks\n+ Output A (or Pair A, B)",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00005",
      "type": "rectangle",
      "x": 340,
      "y": 100,
      "width": 290,
      "height": 96,
      "angle": 0,
      "strokeColor": "#0f766e",
      "backgroundColor": "#f0fdfa",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 98,
      "version": 1,
      "versionNonce": 119,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00006",
          "type": "text"
        },
        {
          "id": "jdg00011",
          "type": "arrow"
        },
        {
          "id": "jdg00012",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00006",
      "type": "text",
      "x": 350,
      "y": 121.75,
      "width": 270,
      "height": 52.5,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 136,
      "version": 1,
      "versionNonce": 161,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "2. Deterministic Gates First\nSchema, Regex, Citation IDs\n(Zero LLM cost; < 10 ms)",
      "fontSize": 14,
      "fontFamily": 2,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "jdg00005",
      "originalText": "2. Deterministic Gates First\nSchema, Regex, Citation IDs\n(Zero LLM cost; < 10 ms)",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00007",
      "type": "rectangle",
      "x": 670,
      "y": 100,
      "width": 330,
      "height": 96,
      "angle": 0,
      "strokeColor": "#d97706",
      "backgroundColor": "#fffbeb",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 124,
      "version": 1,
      "versionNonce": 153,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00008",
          "type": "text"
        },
        {
          "id": "jdg00012",
          "type": "arrow"
        },
        {
          "id": "jdg00013",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00008",
      "type": "text",
      "x": 680,
      "y": 121.75,
      "width": 310,
      "height": 52.5,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 174,
      "version": 1,
      "versionNonce": 207,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "3. Judge Paradigm Selection\nPointwise CoT | Swapped Pairwise\n| RAGAS Claim NLI Decomposition",
      "fontSize": 14,
      "fontFamily": 2,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "jdg00007",
      "originalText": "3. Judge Paradigm Selection\nPointwise CoT | Swapped Pairwise\n| RAGAS Claim NLI Decomposition",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00009",
      "type": "rectangle",
      "x": 1040,
      "y": 100,
      "width": 260,
      "height": 96,
      "angle": 0,
      "strokeColor": "#4338ca",
      "backgroundColor": "#eef2ff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 150,
      "version": 1,
      "versionNonce": 187,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00010",
          "type": "text"
        },
        {
          "id": "jdg00013",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00010",
      "type": "text",
      "x": 1050,
      "y": 121.75,
      "width": 240,
      "height": 52.5,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 212,
      "version": 1,
      "versionNonce": 253,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "4. Calibrated Gate\nCohen kappa >= 0.70\nRogan-Gladen Debias",
      "fontSize": 14,
      "fontFamily": 2,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "jdg00009",
      "originalText": "4. Calibrated Gate\nCohen kappa >= 0.70\nRogan-Gladen Debias",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00011",
      "type": "arrow",
      "x": 300.0,
      "y": 148.0,
      "width": 40.0,
      "height": 0.0,
      "angle": 0,
      "strokeColor": "#1d4ed8",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 348,
      "version": 1,
      "versionNonce": 372,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          40.0,
          0.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00003",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00005",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00012",
      "type": "arrow",
      "x": 630.0,
      "y": 148.0,
      "width": 40.0,
      "height": 0.0,
      "angle": 0,
      "strokeColor": "#0f766e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 377,
      "version": 1,
      "versionNonce": 403,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          40.0,
          0.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00007",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00013",
      "type": "arrow",
      "x": 1000.0,
      "y": 148.0,
      "width": 40.0,
      "height": 0.0,
      "angle": 0,
      "strokeColor": "#d97706",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 406,
      "version": 1,
      "versionNonce": 434,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          40.0,
          0.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00007",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00009",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00014",
      "type": "rectangle",
      "x": 40,
      "y": 232,
      "width": 620,
      "height": 44,
      "angle": 0,
      "strokeColor": "#dc2626",
      "backgroundColor": "#fef2f2",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 215,
      "version": 1,
      "versionNonce": 272,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00015",
          "type": "text"
        },
        {
          "id": "jdg00018",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00015",
      "type": "text",
      "x": 50,
      "y": 244.625,
      "width": 600,
      "height": 18.75,
      "angle": 0,
      "strokeColor": "#991b1b",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 307,
      "version": 1,
      "versionNonce": 368,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "Five Systematic Judge Biases & Mandatory Mitigations",
      "fontSize": 15,
      "fontFamily": 2,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "jdg00014",
      "originalText": "Five Systematic Judge Biases & Mandatory Mitigations",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00016",
      "type": "rectangle",
      "x": 40,
      "y": 294,
      "width": 620,
      "height": 68,
      "angle": 0,
      "strokeColor": "#e11d48",
      "backgroundColor": "#fff1f2",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 241,
      "version": 1,
      "versionNonce": 306,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00017",
          "type": "text"
        },
        {
          "id": "jdg00018",
          "type": "arrow"
        },
        {
          "id": "jdg00021",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00017",
      "type": "text",
      "x": 50,
      "y": 311.75,
      "width": 600,
      "height": 32.5,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 345,
      "version": 1,
      "versionNonce": 414,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "1. Position Bias: Favors first (or second) slot in pairwise prompt\nFix: Dual-pass swap (A,B) and (B,A); count inconsistent flips as Tie",
      "fontSize": 13,
      "fontFamily": 2,
      "textAlign": "left",
      "verticalAlign": "middle",
      "containerId": "jdg00016",
      "originalText": "1. Position Bias: Favors first (or second) slot in pairwise prompt\nFix: Dual-pass swap (A,B) and (B,A); count inconsistent flips as Tie",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00018",
      "type": "arrow",
      "x": 350.0,
      "y": 276.0,
      "width": 0.0,
      "height": 18.0,
      "angle": 0,
      "strokeColor": "#94a3b8",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 551,
      "version": 1,
      "versionNonce": 589,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0.0,
          18.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00014",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00016",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00019",
      "type": "rectangle",
      "x": 40,
      "y": 378,
      "width": 620,
      "height": 68,
      "angle": 0,
      "strokeColor": "#d97706",
      "backgroundColor": "#fffbeb",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 280,
      "version": 1,
      "versionNonce": 357,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00020",
          "type": "text"
        },
        {
          "id": "jdg00021",
          "type": "arrow"
        },
        {
          "id": "jdg00024",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00020",
      "type": "text",
      "x": 50,
      "y": 395.75,
      "width": 600,
      "height": 32.5,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 402,
      "version": 1,
      "versionNonce": 483,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "2. Verbosity Bias: Prefers padded prose over terse accuracy\nFix: Enforce explicit conciseness rubric + atomic claim precision",
      "fontSize": 13,
      "fontFamily": 2,
      "textAlign": "left",
      "verticalAlign": "middle",
      "containerId": "jdg00019",
      "originalText": "2. Verbosity Bias: Prefers padded prose over terse accuracy\nFix: Enforce explicit conciseness rubric + atomic claim precision",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00021",
      "type": "arrow",
      "x": 350.0,
      "y": 362.0,
      "width": 0.0,
      "height": 16.0,
      "angle": 0,
      "strokeColor": "#94a3b8",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 638,
      "version": 1,
      "versionNonce": 682,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0.0,
          16.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00016",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00019",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00022",
      "type": "rectangle",
      "x": 40,
      "y": 462,
      "width": 620,
      "height": 68,
      "angle": 0,
      "strokeColor": "#2563eb",
      "backgroundColor": "#eff6ff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 319,
      "version": 1,
      "versionNonce": 408,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00023",
          "type": "text"
        },
        {
          "id": "jdg00024",
          "type": "arrow"
        },
        {
          "id": "jdg00027",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00023",
      "type": "text",
      "x": 50,
      "y": 479.75,
      "width": 600,
      "height": 32.5,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 459,
      "version": 1,
      "versionNonce": 552,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "3. Self-Enhancement: Prefers outputs matching judge family style\nFix: Evaluate with cross-family judge or multi-model jury",
      "fontSize": 13,
      "fontFamily": 2,
      "textAlign": "left",
      "verticalAlign": "middle",
      "containerId": "jdg00022",
      "originalText": "3. Self-Enhancement: Prefers outputs matching judge family style\nFix: Evaluate with cross-family judge or multi-model jury",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00024",
      "type": "arrow",
      "x": 350.0,
      "y": 446.0,
      "width": 0.0,
      "height": 16.0,
      "angle": 0,
      "strokeColor": "#94a3b8",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 725,
      "version": 1,
      "versionNonce": 775,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0.0,
          16.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00019",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00022",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00025",
      "type": "rectangle",
      "x": 40,
      "y": 546,
      "width": 620,
      "height": 68,
      "angle": 0,
      "strokeColor": "#0f766e",
      "backgroundColor": "#f0fdfa",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 358,
      "version": 1,
      "versionNonce": 459,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00026",
          "type": "text"
        },
        {
          "id": "jdg00027",
          "type": "arrow"
        },
        {
          "id": "jdg00030",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00026",
      "type": "text",
      "x": 50,
      "y": 563.75,
      "width": 600,
      "height": 32.5,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 516,
      "version": 1,
      "versionNonce": 621,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "4. Format / Sycophancy: Rewards Markdown polish or pleasing tone\nFix: Strip decorative formatting; require NLI context support",
      "fontSize": 13,
      "fontFamily": 2,
      "textAlign": "left",
      "verticalAlign": "middle",
      "containerId": "jdg00025",
      "originalText": "4. Format / Sycophancy: Rewards Markdown polish or pleasing tone\nFix: Strip decorative formatting; require NLI context support",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00027",
      "type": "arrow",
      "x": 350.0,
      "y": 530.0,
      "width": 0.0,
      "height": 16.0,
      "angle": 0,
      "strokeColor": "#94a3b8",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 812,
      "version": 1,
      "versionNonce": 868,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0.0,
          16.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00022",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00025",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00028",
      "type": "rectangle",
      "x": 40,
      "y": 630,
      "width": 620,
      "height": 68,
      "angle": 0,
      "strokeColor": "#475569",
      "backgroundColor": "#f8fafc",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 397,
      "version": 1,
      "versionNonce": 510,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00029",
          "type": "text"
        },
        {
          "id": "jdg00030",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00029",
      "type": "text",
      "x": 50,
      "y": 647.75,
      "width": 600,
      "height": 32.5,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 573,
      "version": 1,
      "versionNonce": 690,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "5. Math / Logic Gap: Approves fluent prose with wrong arithmetic\nFix: Run deterministic Python / verifier tools before calling judge",
      "fontSize": 13,
      "fontFamily": 2,
      "textAlign": "left",
      "verticalAlign": "middle",
      "containerId": "jdg00028",
      "originalText": "5. Math / Logic Gap: Approves fluent prose with wrong arithmetic\nFix: Run deterministic Python / verifier tools before calling judge",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00030",
      "type": "arrow",
      "x": 350.0,
      "y": 614.0,
      "width": 0.0,
      "height": 16.0,
      "angle": 0,
      "strokeColor": "#94a3b8",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 899,
      "version": 1,
      "versionNonce": 961,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0.0,
          16.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00025",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00028",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00031",
      "type": "rectangle",
      "x": 700,
      "y": 232,
      "width": 600,
      "height": 44,
      "angle": 0,
      "strokeColor": "#0f766e",
      "backgroundColor": "#f0fdfa",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 436,
      "version": 1,
      "versionNonce": 561,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00032",
          "type": "text"
        },
        {
          "id": "jdg00041",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00032",
      "type": "text",
      "x": 710,
      "y": 244.625,
      "width": 580,
      "height": 18.75,
      "angle": 0,
      "strokeColor": "#115e59",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 630,
      "version": 1,
      "versionNonce": 759,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "Statistical Calibration Loop & CI Operational Rules",
      "fontSize": 15,
      "fontFamily": 2,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "jdg00031",
      "originalText": "Statistical Calibration Loop & CI Operational Rules",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00033",
      "type": "rectangle",
      "x": 700,
      "y": 294,
      "width": 600,
      "height": 82,
      "angle": 0,
      "strokeColor": "#1d4ed8",
      "backgroundColor": "#eff6ff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 462,
      "version": 1,
      "versionNonce": 595,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00034",
          "type": "text"
        },
        {
          "id": "jdg00041",
          "type": "arrow"
        },
        {
          "id": "jdg00042",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00034",
      "type": "text",
      "x": 710,
      "y": 310.625,
      "width": 580,
      "height": 48.75,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 668,
      "version": 1,
      "versionNonce": 805,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "Step A: Stratified Human Golden Set (N = 150-300 traces)\nInclude tricky boundary cases, abstentions & prompt injections;\ncompute Cohen kappa (target >= 0.70 before CI automation).",
      "fontSize": 13,
      "fontFamily": 2,
      "textAlign": "left",
      "verticalAlign": "middle",
      "containerId": "jdg00033",
      "originalText": "Step A: Stratified Human Golden Set (N = 150-300 traces)\nInclude tricky boundary cases, abstentions & prompt injections;\ncompute Cohen kappa (target >= 0.70 before CI automation).",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00035",
      "type": "rectangle",
      "x": 700,
      "y": 396,
      "width": 600,
      "height": 82,
      "angle": 0,
      "strokeColor": "#0f766e",
      "backgroundColor": "#f0fdfa",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 488,
      "version": 1,
      "versionNonce": 629,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00036",
          "type": "text"
        },
        {
          "id": "jdg00042",
          "type": "arrow"
        },
        {
          "id": "jdg00043",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00036",
      "type": "text",
      "x": 710,
      "y": 412.625,
      "width": 580,
      "height": 48.75,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 706,
      "version": 1,
      "versionNonce": 851,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "Step B: Confusion Matrix (Sensitivity & Specificity)\nMeasure Judge TPR & TNR vs. human labels; binary sub-rubrics\noutperform coarse 1-10 scales on auditability.",
      "fontSize": 13,
      "fontFamily": 2,
      "textAlign": "left",
      "verticalAlign": "middle",
      "containerId": "jdg00035",
      "originalText": "Step B: Confusion Matrix (Sensitivity & Specificity)\nMeasure Judge TPR & TNR vs. human labels; binary sub-rubrics\noutperform coarse 1-10 scales on auditability.",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00037",
      "type": "rectangle",
      "x": 700,
      "y": 498,
      "width": 600,
      "height": 92,
      "angle": 0,
      "strokeColor": "#d97706",
      "backgroundColor": "#fffbeb",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 514,
      "version": 1,
      "versionNonce": 663,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00038",
          "type": "text"
        },
        {
          "id": "jdg00043",
          "type": "arrow"
        },
        {
          "id": "jdg00044",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00038",
      "type": "text",
      "x": 710,
      "y": 519.625,
      "width": 580,
      "height": 48.75,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 744,
      "version": 1,
      "versionNonce": 897,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "Step C: Rogan-Gladen True Pass (when TPR + TNR > 1)\ntheta_hat = (p_obs + TNR - 1) / (TPR + TNR - 1)\nNever mistake raw judge rate p_obs for true quality.",
      "fontSize": 13,
      "fontFamily": 2,
      "textAlign": "left",
      "verticalAlign": "middle",
      "containerId": "jdg00037",
      "originalText": "Step C: Rogan-Gladen True Pass (when TPR + TNR > 1)\ntheta_hat = (p_obs + TNR - 1) / (TPR + TNR - 1)\nNever mistake raw judge rate p_obs for true quality.",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00039",
      "type": "rectangle",
      "x": 700,
      "y": 610,
      "width": 600,
      "height": 86,
      "angle": 0,
      "strokeColor": "#334155",
      "backgroundColor": "#f8fafc",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 3
      },
      "seed": 540,
      "version": 1,
      "versionNonce": 697,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": [
        {
          "id": "jdg00040",
          "type": "text"
        },
        {
          "id": "jdg00044",
          "type": "arrow"
        }
      ],
      "updated": 1796200000000,
      "link": null,
      "locked": false
    },
    {
      "id": "jdg00040",
      "type": "text",
      "x": 710,
      "y": 628.625,
      "width": 580,
      "height": 48.75,
      "angle": 0,
      "strokeColor": "#0f172a",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": null,
      "seed": 782,
      "version": 1,
      "versionNonce": 943,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "text": "Step D: Production Hygiene\nPin exact judge model snapshot + temp = 0.0; emit CoT reasoning\nBEFORE score token; audit weekly production human sample.",
      "fontSize": 13,
      "fontFamily": 2,
      "textAlign": "left",
      "verticalAlign": "middle",
      "containerId": "jdg00039",
      "originalText": "Step D: Production Hygiene\nPin exact judge model snapshot + temp = 0.0; emit CoT reasoning\nBEFORE score token; audit weekly production human sample.",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "jdg00041",
      "type": "arrow",
      "x": 1000.0,
      "y": 276.0,
      "width": 0.0,
      "height": 18.0,
      "angle": 0,
      "strokeColor": "#0f766e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 1218,
      "version": 1,
      "versionNonce": 1302,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0.0,
          18.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00031",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00033",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00042",
      "type": "arrow",
      "x": 1000.0,
      "y": 376.0,
      "width": 0.0,
      "height": 20.0,
      "angle": 0,
      "strokeColor": "#1d4ed8",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 1247,
      "version": 1,
      "versionNonce": 1333,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0.0,
          20.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00033",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00035",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00043",
      "type": "arrow",
      "x": 1000.0,
      "y": 478.0,
      "width": 0.0,
      "height": 20.0,
      "angle": 0,
      "strokeColor": "#0f766e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 1276,
      "version": 1,
      "versionNonce": 1364,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0.0,
          20.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00035",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00037",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "jdg00044",
      "type": "arrow",
      "x": 1000.0,
      "y": 590.0,
      "width": 0.0,
      "height": 20.0,
      "angle": 0,
      "strokeColor": "#d97706",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "roundness": {
        "type": 2
      },
      "seed": 1305,
      "version": 1,
      "versionNonce": 1395,
      "isDeleted": false,
      "groupIds": [],
      "boundElements": null,
      "updated": 1796200000000,
      "link": null,
      "locked": false,
      "points": [
        [
          0,
          0
        ],
        [
          0.0,
          20.0
        ]
      ],
      "lastCommittedPoint": null,
      "startBinding": {
        "elementId": "jdg00037",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "jdg00039",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    }
  ],
  "appState": {
    "gridSize": null,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```
%%
