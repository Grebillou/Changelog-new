{

&nbsp; "title": "websnack-bar",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "icon": {

&nbsp;     "type": "icon"

&nbsp;   },

&nbsp;   "content": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "title": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "description": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "text": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "close": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "close-24"

&nbsp;   },

&nbsp;   "border": {

&nbsp;     "type": "container"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "action": {

&nbsp;     "type": "string",

&nbsp;     "default": "Undo"

&nbsp;   },

&nbsp;   "title": {

&nbsp;     "type": "string",

&nbsp;     "default": "Text title"

&nbsp;   },

&nbsp;   "message": {

&nbsp;     "type": "string",

&nbsp;     "default": "Text message"

&nbsp;   },

&nbsp;   "dismissable": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "icon": {

&nbsp;     "type": "string",

&nbsp;     "default": "141183:67380"

&nbsp;   },

&nbsp;   "border": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "function": {

&nbsp;     "type": "string",

&nbsp;     "default": "in progress",

&nbsp;     "enum": \[

&nbsp;       "in progress",

&nbsp;       "success",

&nbsp;       "warning",

&nbsp;       "error"

&nbsp;     ]

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "function=in progress",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "icon",

&nbsp;         "content",

&nbsp;         "text",

&nbsp;         "close",

&nbsp;         "border"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/primary",

&nbsp;         "cornerRadius": "radius/wel/sem/borderRadius/sm",

&nbsp;         "width": 320,

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/xs",

&nbsp;         "paddingLeft": "breakpoints/wel/sem/spacingStatic/insetSquish/sm-h",

&nbsp;         "paddingRight": "breakpoints/wel/sem/spacingStatic/insetSquish/sm-h",

&nbsp;         "paddingTop": "breakpoints/wel/sem/spacingStatic/insetSquish/sm-h",

&nbsp;         "paddingBottom": "breakpoints/wel/sem/spacingStatic/insetSquish/sm-h"

&nbsp;       }

&nbsp;     },

&nbsp;     "icon": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "width": "breakpoints/wel/sem/sizing/icon/sm",

&nbsp;         "height": "breakpoints/wel/sem/sizing/icon/sm"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/icon"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "content": {

&nbsp;       "parent": "root",

&nbsp;       "children": \[

&nbsp;         "title",

&nbsp;         "description"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "primaryAxisAlignItems": "CENTER",

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/2xs"

&nbsp;       }

&nbsp;     },

&nbsp;     "title": {

&nbsp;       "parent": "content",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-primary",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "body-strong-01"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/title"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "description": {

&nbsp;       "parent": "content",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-primary",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "body-regular-01"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "characters": {

&nbsp;           "$ref": "#/props/message"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "text": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-primary",

&nbsp;         "fontFamily": "Roboto",

&nbsp;         "fontWeight": "Regular",

&nbsp;         "lineHeight": 24,

&nbsp;         "textDecoration": "UNDERLINE",

&nbsp;         "width": 38,

&nbsp;         "height": 24

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/action"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "close": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "width": "breakpoints/wel/sem/sizing/icon/sm",

&nbsp;         "height": "breakpoints/wel/sem/sizing/icon/sm"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/dismissable"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "border": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "cornerRadius": 6,

&nbsp;         "width": 320,

&nbsp;         "height": 76,

&nbsp;         "layoutPositioning": "ABSOLUTE",

&nbsp;         "strokes": "colorModes/wel/sem/color/outline-low",

&nbsp;         "strokeWeight": "borders/wel/sem/borderWidth/default"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/border"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": "function=success",

&nbsp;     "configuration": {

&nbsp;       "function": "success"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/success-container-low"

&nbsp;         }

&nbsp;       },

&nbsp;       "icon": {

&nbsp;         "propReferences": {

&nbsp;           "mainComponent": null

&nbsp;         }

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/on-surface-mid"

&nbsp;         }

&nbsp;       },

&nbsp;       "description": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/on-surface-mid"

&nbsp;         }

&nbsp;       },

&nbsp;       "text": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/link",

&nbsp;           "textDecoration": "NONE"

&nbsp;         }

&nbsp;       },

&nbsp;       "border": {

&nbsp;         "styles": {

&nbsp;           "strokes": "colorModes/wel/sem/color/outline-success"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "function=warning",

&nbsp;     "configuration": {

&nbsp;       "function": "warning"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/warning-container-low"

&nbsp;         }

&nbsp;       },

&nbsp;       "icon": {

&nbsp;         "propReferences": {

&nbsp;           "mainComponent": null

&nbsp;         }

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/on-surface-mid"

&nbsp;         }

&nbsp;       },

&nbsp;       "description": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/on-surface-mid"

&nbsp;         }

&nbsp;       },

&nbsp;       "text": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/link",

&nbsp;           "textDecoration": "NONE"

&nbsp;         }

&nbsp;       },

&nbsp;       "border": {

&nbsp;         "styles": {

&nbsp;           "strokes": "colorModes/wel/sem/color/outline-warning"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "function=error",

&nbsp;     "configuration": {

&nbsp;       "function": "error"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/danger-container-low"

&nbsp;         }

&nbsp;       },

&nbsp;       "icon": {

&nbsp;         "propReferences": {

&nbsp;           "mainComponent": null

&nbsp;         }

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/on-surface-mid"

&nbsp;         }

&nbsp;       },

&nbsp;       "description": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/on-surface-mid"

&nbsp;         }

&nbsp;       },

&nbsp;       "text": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/link",

&nbsp;           "textDecoration": "NONE"

&nbsp;         }

&nbsp;       },

&nbsp;       "border": {

&nbsp;         "styles": {

&nbsp;           "strokes": "colorModes/wel/sem/color/outline-danger"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[]

}

