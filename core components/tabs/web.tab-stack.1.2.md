{

&nbsp; "title": "webtab-stack",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "icon": {

&nbsp;     "type": "icon"

&nbsp;   },

&nbsp;   "label": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "label-2": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "focus": {

&nbsp;     "type": "vector"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "label": {

&nbsp;     "type": "string",

&nbsp;     "default": "Tab label"

&nbsp;   },

&nbsp;   "icon": {

&nbsp;     "type": "string",

&nbsp;     "default": "137719:280455"

&nbsp;   },

&nbsp;   "focus": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "label-2": {

&nbsp;     "type": "string",

&nbsp;     "default": "(24)"

&nbsp;   },

&nbsp;   "state": {

&nbsp;     "type": "string",

&nbsp;     "default": "default",

&nbsp;     "enum": \[

&nbsp;       "default",

&nbsp;       "hover",

&nbsp;       "pressed",

&nbsp;       "current",

&nbsp;       "disabled"

&nbsp;     ]

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": ":state=default",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "icon",

&nbsp;         "label",

&nbsp;         "label-2",

&nbsp;         "focus"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "width": 146,

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/xs"

&nbsp;       }

&nbsp;     },

&nbsp;     "icon": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "Colors/⚙️ doc/purple-overlay-02",

&nbsp;         "width": "breakpoints/wel/sem/sizing/icon/sm",

&nbsp;         "height": "breakpoints/wel/sem/sizing/icon/sm"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/icon"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "label": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-hi",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "label-regular-01"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "characters": {

&nbsp;           "$ref": "#/props/label"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "label-2": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-low",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "label-regular-01",

&nbsp;         "textAlignHorizontal": "CENTER"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/label 2"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "focus": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "width": 154,

&nbsp;         "height": 32,

&nbsp;         "x": -4,

&nbsp;         "y": -4,

&nbsp;         "layoutPositioning": "ABSOLUTE",

&nbsp;         "strokes": "colorModes/wel/sem/color/focus",

&nbsp;         "strokeWeight": 2

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/focus"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": ":state=hover",

&nbsp;     "configuration": {

&nbsp;       ":state": "hover"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "strokes": "colorModes/wel/sem/color/outline-accent",

&nbsp;           "strokeTopWeight": 0,

&nbsp;           "strokeBottomWeight": 0,

&nbsp;           "strokeLeftWeight": 0,

&nbsp;           "strokeRightWeight": "borders/wel/sem/borderWidth/current"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": ":state=pressed",

&nbsp;     "configuration": {

&nbsp;       ":state": "pressed"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "strokes": "colorModes/wel/sem/color/pressed/accent",

&nbsp;           "strokeTopWeight": 0,

&nbsp;           "strokeBottomWeight": 0,

&nbsp;           "strokeLeftWeight": 0,

&nbsp;           "strokeRightWeight": "borders/wel/sem/borderWidth/current"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": ":state=current",

&nbsp;     "configuration": {

&nbsp;       ":state": "current"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "strokes": "colorModes/wel/sem/color/outline-accent",

&nbsp;           "strokeTopWeight": 0,

&nbsp;           "strokeBottomWeight": 0,

&nbsp;           "strokeLeftWeight": 0,

&nbsp;           "strokeRightWeight": "borders/wel/sem/borderWidth/current"

&nbsp;         }

&nbsp;       },

&nbsp;       "label": {

&nbsp;         "styles": {

&nbsp;           "textStyleId": "label-strong-01"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": ":state=disabled",

&nbsp;     "configuration": {

&nbsp;       ":state": "disabled"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "children": \[

&nbsp;           "icon",

&nbsp;           "label",

&nbsp;           "label-2"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "opacity": 0.38

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[]

}

