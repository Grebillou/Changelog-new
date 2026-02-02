{

&nbsp; "title": "webtooltip",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "text": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "caret": {

&nbsp;     "type": "vector"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "text": {

&nbsp;     "type": "string",

&nbsp;     "default": "Duis mollis, est non commodo luctus, nisi erat porttitor ligula, eget lacinia odio sem nec elit donec id elit non mi porta gravida at eget metus. "

&nbsp;   },

&nbsp;   "alignment": {

&nbsp;     "type": "string",

&nbsp;     "default": "start",

&nbsp;     "enum": \[

&nbsp;       "center",

&nbsp;       "start",

&nbsp;       "end"

&nbsp;     ]

&nbsp;   },

&nbsp;   "position-to-trigger": {

&nbsp;     "type": "string",

&nbsp;     "default": "bottom",

&nbsp;     "enum": \[

&nbsp;       "bottom",

&nbsp;       "left",

&nbsp;       "right",

&nbsp;       "top"

&nbsp;     ]

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "alignment=start, position to trigger=bottom",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "text",

&nbsp;         "caret"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/surface-container-hi",

&nbsp;         "cornerRadius": "radius/wel/sem/borderRadius/sm",

&nbsp;         "width": 288,

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "paddingLeft": "breakpoints/wel/sem/spacingStatic/inset/md",

&nbsp;         "paddingRight": "breakpoints/wel/sem/spacingStatic/inset/md",

&nbsp;         "paddingTop": "breakpoints/wel/sem/spacingStatic/inset/md",

&nbsp;         "paddingBottom": "breakpoints/wel/sem/spacingStatic/inset/md"

&nbsp;       }

&nbsp;     },

&nbsp;     "text": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-mid",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "FILL",

&nbsp;         "textStyleId": "body-regular-02"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "characters": {

&nbsp;           "$ref": "#/props/text"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "caret": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/surface-container-hi",

&nbsp;         "width": 14,

&nbsp;         "height": 8,

&nbsp;         "x": 16,

&nbsp;         "y": -8,

&nbsp;         "layoutPositioning": "ABSOLUTE",

&nbsp;         "strokeAlign": "CENTER"

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": "alignment=start, position to trigger=top",

&nbsp;     "configuration": {

&nbsp;       "position to trigger": "top"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "primaryAxisAlignItems": "MAX"

&nbsp;         }

&nbsp;       },

&nbsp;       "caret": {

&nbsp;         "styles": {

&nbsp;           "y": 120

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "alignment=center, position to trigger=bottom",

&nbsp;     "configuration": {

&nbsp;       "alignment": "center"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "counterAxisAlignItems": "CENTER"

&nbsp;         }

&nbsp;       },

&nbsp;       "caret": {

&nbsp;         "styles": {

&nbsp;           "x": 137

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "alignment=end, position to trigger=bottom",

&nbsp;     "configuration": {

&nbsp;       "alignment": "end"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "counterAxisAlignItems": "MAX"

&nbsp;         }

&nbsp;       },

&nbsp;       "caret": {

&nbsp;         "styles": {

&nbsp;           "x": 258

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[

&nbsp;   {

&nbsp;     "position to trigger": "left"

&nbsp;   },

&nbsp;   {

&nbsp;     "position to trigger": "right"

&nbsp;   }

&nbsp; ]

}

