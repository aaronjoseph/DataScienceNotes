---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Excalidraw Data

## Text Elements
LLM Context Windows: Lost in the Middle & Overflow Fixes ^ctx00001

A larger window costs more, runs slower, and can still miss facts buried in the middle. ^ctx00002

1. Why Bigger Is Not Always Better ('Lost in the Middle') ^ctx00004

Start of Context
(System prompt + top docs)
HIGH model attention ^ctx00006

Middle of Long Context
(Old turns + noisy chunks)
LOW attention — easy to miss! ^ctx00008

End of Context
(Latest user question)
HIGH model attention ^ctx00010

2. Managing Context Window Overflow in Chat Apps ^ctx00014

Truncate / Slide
Drop oldest turns
Keep last K messages
(Fast, loses old facts) ^ctx00016

Summarize History
Compress older turns
into a running summary
(Compact, small cost) ^ctx00018

Retrieve (RAG)
Fetch only top-K
relevant past chunks
(Best for huge history) ^ctx00020

Fresh Session
Reset thread cleanly
on topic switch
(Zero stale drift) ^ctx00022

Token budget = System Prompt + Retrieved Context + Chat History + Output Reserve <= Max Context ^ctx00024

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [
    {
      "id": "ctx00001",
      "type": "text",
      "x": 40,
      "y": 14,
      "width": 784,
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
      "text": "LLM Context Windows: Lost in the Middle & Overflow Fixes",
      "originalText": "LLM Context Windows: Lost in the Middle & Overflow Fixes",
      "fontSize": 24,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "ctx00002",
      "type": "text",
      "x": 40,
      "y": 54,
      "width": 761,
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
      "text": "A larger window costs more, runs slower, and can still miss facts buried in the middle.",
      "originalText": "A larger window costs more, runs slower, and can still miss facts buried in the middle.",
      "fontSize": 15,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "ctx00003",
      "type": "rectangle",
      "x": 40,
      "y": 98,
      "width": 1020,
      "height": 178,
      "angle": 0,
      "strokeColor": "#e67700",
      "backgroundColor": "#fff9db",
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
      "id": "ctx00004",
      "type": "text",
      "x": 60,
      "y": 112,
      "width": 533,
      "height": 20,
      "angle": 0,
      "strokeColor": "#d9480f",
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
      "text": "1. Why Bigger Is Not Always Better ('Lost in the Middle')",
      "originalText": "1. Why Bigger Is Not Always Better ('Lost in the Middle')",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "ctx00005",
      "type": "rectangle",
      "x": 60,
      "y": 152,
      "width": 270,
      "height": 96,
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
      "seed": 5115,
      "version": 1,
      "versionNonce": 6185,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "ctx00006",
          "type": "text"
        },
        {
          "id": "ctx00011",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "ctx00006",
      "type": "text",
      "x": 95.0,
      "y": 175.5,
      "width": 200,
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
      "text": "Start of Context\n(System prompt + top docs)\nHIGH model attention",
      "originalText": "Start of Context\n(System prompt + top docs)\nHIGH model attention",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "ctx00005",
      "lineHeight": 1.25
    },
    {
      "id": "ctx00007",
      "type": "rectangle",
      "x": 385,
      "y": 152,
      "width": 300,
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
          "id": "ctx00008",
          "type": "text"
        },
        {
          "id": "ctx00011",
          "type": "arrow"
        },
        {
          "id": "ctx00012",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "ctx00008",
      "type": "text",
      "x": 423.5,
      "y": 175.5,
      "width": 223,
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
      "text": "Middle of Long Context\n(Old turns + noisy chunks)\nLOW attention \u2014 easy to miss!",
      "originalText": "Middle of Long Context\n(Old turns + noisy chunks)\nLOW attention \u2014 easy to miss!",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "ctx00007",
      "lineHeight": 1.25
    },
    {
      "id": "ctx00009",
      "type": "rectangle",
      "x": 740,
      "y": 152,
      "width": 300,
      "height": 96,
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
          "id": "ctx00010",
          "type": "text"
        },
        {
          "id": "ctx00012",
          "type": "arrow"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "ctx00010",
      "type": "text",
      "x": 805.0,
      "y": 175.5,
      "width": 170,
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
      "seed": 5230,
      "version": 1,
      "versionNonce": 6370,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "End of Context\n(Latest user question)\nHIGH model attention",
      "originalText": "End of Context\n(Latest user question)\nHIGH model attention",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "ctx00009",
      "lineHeight": 1.25
    },
    {
      "id": "ctx00011",
      "type": "arrow",
      "x": 330,
      "y": 200,
      "width": 55,
      "height": 0,
      "angle": 0,
      "strokeColor": "#868e96",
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
          55,
          0
        ]
      ],
      "startBinding": {
        "elementId": "ctx00005",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "ctx00007",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "ctx00012",
      "type": "arrow",
      "x": 685,
      "y": 200,
      "width": 55,
      "height": 0,
      "angle": 0,
      "strokeColor": "#868e96",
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
          55,
          0
        ]
      ],
      "startBinding": {
        "elementId": "ctx00007",
        "focus": 0,
        "gap": 4
      },
      "endBinding": {
        "elementId": "ctx00009",
        "focus": 0,
        "gap": 4
      },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    },
    {
      "id": "ctx00013",
      "type": "rectangle",
      "x": 40,
      "y": 300,
      "width": 1020,
      "height": 214,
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
      "id": "ctx00014",
      "type": "text",
      "x": 60,
      "y": 314,
      "width": 449,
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
      "seed": 5322,
      "version": 1,
      "versionNonce": 6518,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "2. Managing Context Window Overflow in Chat Apps",
      "originalText": "2. Managing Context Window Overflow in Chat Apps",
      "fontSize": 16,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "lineHeight": 1.25
    },
    {
      "id": "ctx00015",
      "type": "rectangle",
      "x": 60,
      "y": 356,
      "width": 224,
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
      "seed": 5345,
      "version": 1,
      "versionNonce": 6555,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "ctx00016",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "ctx00016",
      "type": "text",
      "x": 83.5,
      "y": 390.5,
      "width": 177,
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
      "text": "Truncate / Slide\nDrop oldest turns\nKeep last K messages\n(Fast, loses old facts)",
      "originalText": "Truncate / Slide\nDrop oldest turns\nKeep last K messages\n(Fast, loses old facts)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "ctx00015",
      "lineHeight": 1.25
    },
    {
      "id": "ctx00017",
      "type": "rectangle",
      "x": 312,
      "y": 356,
      "width": 224,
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
      "seed": 5391,
      "version": 1,
      "versionNonce": 6629,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "ctx00018",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "ctx00018",
      "type": "text",
      "x": 339.0,
      "y": 390.5,
      "width": 170,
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
      "text": "Summarize History\nCompress older turns\ninto a running summary\n(Compact, small cost)",
      "originalText": "Summarize History\nCompress older turns\ninto a running summary\n(Compact, small cost)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "ctx00017",
      "lineHeight": 1.25
    },
    {
      "id": "ctx00019",
      "type": "rectangle",
      "x": 564,
      "y": 356,
      "width": 224,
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
      "seed": 5437,
      "version": 1,
      "versionNonce": 6703,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "ctx00020",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "ctx00020",
      "type": "text",
      "x": 587.5,
      "y": 390.5,
      "width": 177,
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
      "text": "Retrieve (RAG)\nFetch only top-K\nrelevant past chunks\n(Best for huge history)",
      "originalText": "Retrieve (RAG)\nFetch only top-K\nrelevant past chunks\n(Best for huge history)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "ctx00019",
      "lineHeight": 1.25
    },
    {
      "id": "ctx00021",
      "type": "rectangle",
      "x": 816,
      "y": 356,
      "width": 224,
      "height": 134,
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
      "seed": 5483,
      "version": 1,
      "versionNonce": 6777,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "ctx00022",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "ctx00022",
      "type": "text",
      "x": 850.5,
      "y": 390.5,
      "width": 155,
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
      "text": "Fresh Session\nReset thread cleanly\non topic switch\n(Zero stale drift)",
      "originalText": "Fresh Session\nReset thread cleanly\non topic switch\n(Zero stale drift)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "ctx00021",
      "lineHeight": 1.25
    },
    {
      "id": "ctx00023",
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
      "seed": 5529,
      "version": 1,
      "versionNonce": 6851,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "ctx00024",
          "type": "text"
        }
      ],
      "updated": 1700000000000,
      "link": null,
      "locked": false
    },
    {
      "id": "ctx00024",
      "type": "text",
      "x": 162.5,
      "y": 560.0,
      "width": 775,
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
      "seed": 5552,
      "version": 1,
      "versionNonce": 6888,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1700000000000,
      "link": null,
      "locked": false,
      "text": "Token budget = System Prompt + Retrieved Context + Chat History + Output Reserve <= Max Context",
      "originalText": "Token budget = System Prompt + Retrieved Context + Chat History + Output Reserve <= Max Context",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "ctx00023",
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
