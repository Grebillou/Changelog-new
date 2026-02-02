{

&nbsp; "title": "aemcard",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "appendix": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "contentcardappendix"

&nbsp;   },

&nbsp;   "textsaction": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "texts": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "title": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "subtitle": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "description": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "action": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "contentcardaction"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "subtitle": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "description": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "action": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "breakpoint": {

&nbsp;     "type": "string",

&nbsp;     "default": "mobile (320-767)",

&nbsp;     "enum": \[

&nbsp;       "mobile (320-767)",

&nbsp;       "tablet (768-1023)",

&nbsp;       "desktop-sm (1024-1279)",

&nbsp;       "desktop-md (1280-1439)"

&nbsp;     ]

&nbsp;   },

&nbsp;   "appendix-left": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "appendix-top": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "breakpoint=mobile (320-767)",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "appendix",

&nbsp;         "textsaction"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/surface-container-low",

&nbsp;         "cornerRadius": 6,

&nbsp;         "width": 343,

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "strokes": "colorModes/wel/sem/color/outline-low",

&nbsp;         "strokeWeight": "borders/wel/sem/borderWidth/default",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingDynamic/inline/sm",

&nbsp;         "paddingLeft": "breakpoints/wel/sem/spacingDynamic/inset/xs",

&nbsp;         "paddingRight": "breakpoints/wel/sem/spacingDynamic/inset/xs",

&nbsp;         "paddingTop": "breakpoints/wel/sem/spacingDynamic/inset/xs",

&nbsp;         "paddingBottom": "breakpoints/wel/sem/spacingDynamic/inset/xs"

&nbsp;       }

&nbsp;     },

&nbsp;     "appendix": {

&nbsp;       "parent": "textsaction",

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "width": 72,

&nbsp;         "height": 72

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "asset": "icon"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/appendix top"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "textsaction": {

&nbsp;       "parent": "root",

&nbsp;       "children": \[

&nbsp;         "appendix",

&nbsp;         "texts",

&nbsp;         "action"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/lg"

&nbsp;       }

&nbsp;     },

&nbsp;     "texts": {

&nbsp;       "parent": "textsaction",

&nbsp;       "children": \[

&nbsp;         "title",

&nbsp;         "subtitle",

&nbsp;         "description"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/sm"

&nbsp;       }

&nbsp;     },

&nbsp;     "title": {

&nbsp;       "parent": "texts",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-mid",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "title-03"

&nbsp;       }

&nbsp;     },

&nbsp;     "subtitle": {

&nbsp;       "parent": "texts",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-low",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "body-regular-01"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/subtitle"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "description": {

&nbsp;       "parent": "texts",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-mid",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "body-regular-01"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/description"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "action": {

&nbsp;       "parent": "textsaction",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "action": "link-icon"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/action"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": "breakpoint=tablet (768-1023)",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "tablet (768-1023)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 396

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-sm (1024-1279)",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-sm (1024-1279)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 468

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-md (1280-1439)",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-md (1280-1439)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 564

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[]

}

