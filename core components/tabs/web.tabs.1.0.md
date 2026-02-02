{

&nbsp; "title": "webtabs",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "border-bottom": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webseparator"

&nbsp;   },

&nbsp;   "webtab-inline": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webtab-inline"

&nbsp;   },

&nbsp;   "tab": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "slot-horizontal2"

&nbsp;   },

&nbsp;   "truncation": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "truncation-left": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "webbutton-icon": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webbutton-icon"

&nbsp;   },

&nbsp;   "truncation-right": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "webtab-stack": {

&nbsp;     "type": "instance",

&nbsp;     "detectedIn": "align=flex-start, display=stack",

&nbsp;     "instanceOf": "webtab-stack"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "truncation": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "align": {

&nbsp;     "type": "string",

&nbsp;     "default": "flex-start",

&nbsp;     "enum": \[

&nbsp;       "center",

&nbsp;       "flex-start"

&nbsp;     ]

&nbsp;   },

&nbsp;   "display": {

&nbsp;     "type": "string",

&nbsp;     "default": "inline",

&nbsp;     "enum": \[

&nbsp;       "inline",

&nbsp;       "stack"

&nbsp;     ]

&nbsp;   },

&nbsp;   "more-tabs": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "right-button": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "left-button": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "tabs": {

&nbsp;     "type": "string",

&nbsp;     "default": "158883:71737"

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "align=flex-start, display=inline",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "border-bottom",

&nbsp;         "webtab-inline",

&nbsp;         "webtab-inline",

&nbsp;         "webtab-inline",

&nbsp;         "webtab-inline",

&nbsp;         "webtab-inline",

&nbsp;         "webtab-inline",

&nbsp;         "tab",

&nbsp;         "truncation"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/xl"

&nbsp;       }

&nbsp;     },

&nbsp;     "border-bottom": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/outline-low",

&nbsp;         "y": 47,

&nbsp;         "layoutPositioning": "ABSOLUTE",

&nbsp;         "width": 332,

&nbsp;         "height": 1

&nbsp;       }

&nbsp;     },

&nbsp;     "webtab-inline": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "label-2": "false",

&nbsp;         "focus": "false",

&nbsp;         "icon": "137719280455",

&nbsp;         "label": "tab-label",

&nbsp;         "display": "inline",

&nbsp;         "state": "default"

&nbsp;       }

&nbsp;     },

&nbsp;     "tab": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "width": 221,

&nbsp;         "height": 48

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "content": "15888371734"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/more tabs"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "truncation": {

&nbsp;       "parent": "root",

&nbsp;       "children": \[

&nbsp;         "truncation-left",

&nbsp;         "truncation-right"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "locked": true,

&nbsp;         "width": 332,

&nbsp;         "height": 44,

&nbsp;         "primaryAxisAlignItems": "SPACE\_BETWEEN",

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutPositioning": "ABSOLUTE",

&nbsp;         "y": 44

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/truncation"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "truncation-left": {

&nbsp;       "parent": "truncation",

&nbsp;       "children": \[

&nbsp;         "webbutton-icon"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "height": 44,

&nbsp;         "primaryAxisAlignItems": "MAX",

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "paddingRight": 16

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/-> left button"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "webbutton-icon": {

&nbsp;       "parent": "truncation-right",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/primary",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "icon": "16040482304",

&nbsp;         "size": "xs",

&nbsp;         "function": "secondary",

&nbsp;         "state": "default"

&nbsp;       }

&nbsp;     },

&nbsp;     "truncation-right": {

&nbsp;       "parent": "truncation",

&nbsp;       "children": \[

&nbsp;         "webbutton-icon"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "height": 44,

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "x": 284,

&nbsp;         "paddingLeft": 16

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/-> right button"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "webtab-stack": {

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "label-2": "false",

&nbsp;         "label": "tab-label",

&nbsp;         "icon": "137719280455",

&nbsp;         "focus": "false",

&nbsp;         "state": "default"

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": "align=flex-start, display=stack",

&nbsp;     "configuration": {

&nbsp;       "display": "stack"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "children": \[

&nbsp;           "webtab-stack",

&nbsp;           "webtab-stack",

&nbsp;           "webtab-stack",

&nbsp;           "tab"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "layoutMode": "VERTICAL",

&nbsp;           "strokes": "colorModes/wel/sem/color/outline-low",

&nbsp;           "strokeTopWeight": 0,

&nbsp;           "strokeBottomWeight": 0,

&nbsp;           "strokeLeftWeight": 0,

&nbsp;           "strokeRightWeight": "borders/wel/sem/borderWidth/default",

&nbsp;           "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/lg"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtab-stack": {

&nbsp;         "parent": "root",

&nbsp;         "propConfigurations": {

&nbsp;           "icon": "true",

&nbsp;           "focus": "false",

&nbsp;           "label-2": "true"

&nbsp;         }

&nbsp;       },

&nbsp;       "tab": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingVertical": "HUG"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtab-inline": {

&nbsp;         "propConfigurations": {

&nbsp;           "focus": "false",

&nbsp;           "icon": "true",

&nbsp;           "label-2": "true"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "align=center, display=inline",

&nbsp;     "configuration": {

&nbsp;       "align": "center"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "primaryAxisAlignItems": "CENTER"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtab-inline": {

&nbsp;         "propConfigurations": {

&nbsp;           "focus": "false",

&nbsp;           "icon": "true",

&nbsp;           "label-2": "true"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtab-stack": {

&nbsp;         "propConfigurations": {

&nbsp;           "icon": "true",

&nbsp;           "focus": "false",

&nbsp;           "label-2": "true"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[]

}

