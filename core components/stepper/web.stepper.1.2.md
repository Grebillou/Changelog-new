{

&nbsp; "title": "webstepper",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "caption": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "count": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "label": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "currentbonus": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "separator": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "total": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "total-label": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "subtitle": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "bars": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "current": {

&nbsp;     "type": "vector"

&nbsp;   },

&nbsp;   "tip": {

&nbsp;     "type": "vector"

&nbsp;   },

&nbsp;   "bar": {

&nbsp;     "type": "vector"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "total-label": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "count": {

&nbsp;     "type": "string",

&nbsp;     "default": "1"

&nbsp;   },

&nbsp;   "total": {

&nbsp;     "type": "string",

&nbsp;     "default": "3"

&nbsp;   },

&nbsp;   "subtitle": {

&nbsp;     "type": "string",

&nbsp;     "default": "Subtitle"

&nbsp;   },

&nbsp;   "separator": {

&nbsp;     "type": "string",

&nbsp;     "default": "/"

&nbsp;   },

&nbsp;   "label": {

&nbsp;     "type": "string",

&nbsp;     "default": "label"

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "DEFAULT",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "caption",

&nbsp;         "bars"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "width": 343,

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/sm",

&nbsp;         "counterAxisSpacing": 6

&nbsp;       }

&nbsp;     },

&nbsp;     "caption": {

&nbsp;       "parent": "root",

&nbsp;       "children": \[

&nbsp;         "count",

&nbsp;         "subtitle"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       }

&nbsp;     },

&nbsp;     "count": {

&nbsp;       "parent": "caption",

&nbsp;       "children": \[

&nbsp;         "label",

&nbsp;         "currentbonus",

&nbsp;         "separator",

&nbsp;         "total",

&nbsp;         "total-label"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "counterAxisAlignItems": "BASELINE",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/2xs",

&nbsp;         "counterAxisSpacing": 4

&nbsp;       }

&nbsp;     },

&nbsp;     "label": {

&nbsp;       "parent": "count",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/accent",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "title-01"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "characters": {

&nbsp;           "$ref": "#/props/label"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "currentbonus": {

&nbsp;       "parent": "count",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/accent",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "title-01"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "characters": {

&nbsp;           "$ref": "#/props/count"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "separator": {

&nbsp;       "parent": "count",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/accent",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "body-regular-02"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "characters": {

&nbsp;           "$ref": "#/props/separator"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "total": {

&nbsp;       "parent": "bars",

&nbsp;       "children": \[

&nbsp;         "tip",

&nbsp;         "bar"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       }

&nbsp;     },

&nbsp;     "total-label": {

&nbsp;       "parent": "count",

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "fills": "colorModes/wel/sem/color/accent",

&nbsp;         "textStyleId": "body-regular-02",

&nbsp;         "width": 30,

&nbsp;         "height": 20

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/total-label"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "subtitle": {

&nbsp;       "parent": "caption",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-mid",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "body-regular-02"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "characters": {

&nbsp;           "$ref": "#/props/subtitle"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "bars": {

&nbsp;       "parent": "root",

&nbsp;       "children": \[

&nbsp;         "current",

&nbsp;         "total"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": -1

&nbsp;       }

&nbsp;     },

&nbsp;     "current": {

&nbsp;       "parent": "bars",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/accent",

&nbsp;         "width": 114.33,

&nbsp;         "height": 8

&nbsp;       }

&nbsp;     },

&nbsp;     "tip": {

&nbsp;       "parent": "total",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/outline-low",

&nbsp;         "width": 5,

&nbsp;         "height": 8,

&nbsp;         "strokeAlign": "OUTSIDE"

&nbsp;       }

&nbsp;     },

&nbsp;     "bar": {

&nbsp;       "parent": "total",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/outline-low",

&nbsp;         "height": 8,

&nbsp;         "layoutSizingHorizontal": "FILL"

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "invalidConfigurations": \[]

}

