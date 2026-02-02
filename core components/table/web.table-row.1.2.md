{

&nbsp; "title": "webtable-row",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "webbutton-icon": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webbutton-icon"

&nbsp;   },

&nbsp;   "title": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "content-col-title"

&nbsp;   },

&nbsp;   "grey-background": {

&nbsp;     "type": "vector",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), type=default"

&nbsp;   },

&nbsp;   "basetable-row": {

&nbsp;     "type": "instance",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), type=default",

&nbsp;     "instanceOf": "basetable-row"

&nbsp;   },

&nbsp;   "table-row": {

&nbsp;     "type": "instance",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), type=expand",

&nbsp;     "instanceOf": "basetable-row"

&nbsp;   },

&nbsp;   "content": {

&nbsp;     "type": "container",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), type=expand"

&nbsp;   },

&nbsp;   "text": {

&nbsp;     "type": "text",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), type=expand"

&nbsp;   },

&nbsp;   "accordion": {

&nbsp;     "type": "instance",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), type=accordion",

&nbsp;     "instanceOf": "content-accordion"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "background": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "dropdown-text": {

&nbsp;     "type": "string",

&nbsp;     "default": "Enjoy complimentary breakfast at weekends when you book a stay through direct channels: all.accor.com, the Accor All app, our Call Centers or the hotel. Regular breakfast will be served free of charge to all guests staying in the member’s room (excluding room service and gratuities). Hotels that do not have a restaurant or only offer rates where breakfast is already included do not participate in this offer. In Asia Pacific, enjoy complimentary breakfast."

&nbsp;   },

&nbsp;   "expanded": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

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

&nbsp;   "type": {

&nbsp;     "type": "string",

&nbsp;     "default": "title",

&nbsp;     "enum": \[

&nbsp;       "title",

&nbsp;       "title-loyalty",

&nbsp;       "title-custom",

&nbsp;       "default",

&nbsp;       "expand",

&nbsp;       "accordion"

&nbsp;     ]

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "breakpoint=mobile (320-767), type=title",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "webbutton-icon",

&nbsp;         "title",

&nbsp;         "webbutton-icon"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/surface-container-low",

&nbsp;         "width": 343,

&nbsp;         "primaryAxisAlignItems": "CENTER",

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "strokes": "colorModes/wel/sem/color/outline-low",

&nbsp;         "strokeBottomWeight": "borders/wel/sem/borderWidth/default",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/xs",

&nbsp;         "paddingLeft": "breakpoints/wel/sem/spacingStatic/inset/md",

&nbsp;         "paddingRight": "breakpoints/wel/sem/spacingStatic/inset/md",

&nbsp;         "paddingTop": "breakpoints/wel/sem/spacingStatic/inset/md",

&nbsp;         "paddingBottom": "breakpoints/wel/sem/spacingStatic/inset/md"

&nbsp;       }

&nbsp;     },

&nbsp;     "webbutton-icon": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/primary",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "icon": "16176086207",

&nbsp;         "size": "sm",

&nbsp;         "function": "secondary",

&nbsp;         "state": "default"

&nbsp;       }

&nbsp;     },

&nbsp;     "title": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "current": "true",

&nbsp;         "label": "status-label",

&nbsp;         "icon": "false",

&nbsp;         "title": "column-title",

&nbsp;         "type": "default"

&nbsp;       }

&nbsp;     },

&nbsp;     "grey-background": {

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "fills": "colorModes/wel/sem/color/surface-container-mid",

&nbsp;         "width": 343,

&nbsp;         "height": 56,

&nbsp;         "layoutPositioning": "ABSOLUTE"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/background"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "basetable-row": {

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "columns": "2"

&nbsp;       }

&nbsp;     },

&nbsp;     "table-row": {

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "columns": "2"

&nbsp;       }

&nbsp;     },

&nbsp;     "content": {

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "width": 311,

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "itemReverseZIndex": true,

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "paddingBottom": "breakpoints/wel/sem/spacingStatic/stack/md"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/expanded"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "text": {

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-mid",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "body-regular-02"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "characters": {

&nbsp;           "$ref": "#/props/dropdown-text"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "accordion": {

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "height": 56

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "appendix": "false",

&nbsp;         "state": "default"

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), type=title-loyalty",

&nbsp;     "configuration": {

&nbsp;       "type": "title-loyalty"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/md",

&nbsp;           "paddingLeft": "breakpoints/wel/sem/spacingStatic/pinchHorizontal/md",

&nbsp;           "paddingRight": "breakpoints/wel/sem/spacingStatic/pinchHorizontal/md",

&nbsp;           "paddingTop": 0,

&nbsp;           "paddingBottom": 0

&nbsp;         }

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FIXED",

&nbsp;           "width": 215

&nbsp;         },

&nbsp;         "propConfigurations": {

&nbsp;           "current": "true",

&nbsp;           "label": "classic",

&nbsp;           "icon": "false",

&nbsp;           "type": "loyalty"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), type=title-custom",

&nbsp;     "configuration": {

&nbsp;       "type": "title-custom"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/md"

&nbsp;         }

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "styles": {

&nbsp;           "fills": "Colors/⚙️ doc/purple-overlay-02"

&nbsp;         },

&nbsp;         "propConfigurations": {

&nbsp;           "description": "true"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), type=default",

&nbsp;     "configuration": {

&nbsp;       "type": "default"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "children": \[

&nbsp;           "grey-background",

&nbsp;           "basetable-row"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "primaryAxisAlignItems": "MIN",

&nbsp;           "counterAxisAlignItems": "MIN",

&nbsp;           "layoutMode": "VERTICAL",

&nbsp;           "strokes": null,

&nbsp;           "strokeWeight": null,

&nbsp;           "itemSpacing": 0,

&nbsp;           "paddingLeft": "breakpoints/wel/sem/spacingStatic/pinchHorizontal/md",

&nbsp;           "paddingRight": "breakpoints/wel/sem/spacingStatic/pinchHorizontal/md",

&nbsp;           "paddingTop": 0,

&nbsp;           "paddingBottom": 0

&nbsp;         }

&nbsp;       },

&nbsp;       "grey-background": {

&nbsp;         "parent": "root"

&nbsp;       },

&nbsp;       "basetable-row": {

&nbsp;         "parent": "root"

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "propConfigurations": {

&nbsp;           "icon": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), type=expand",

&nbsp;     "configuration": {

&nbsp;       "type": "expand"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "children": \[

&nbsp;           "grey-background",

&nbsp;           "table-row",

&nbsp;           "content"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "primaryAxisAlignItems": "MIN",

&nbsp;           "counterAxisAlignItems": "MIN",

&nbsp;           "layoutMode": "VERTICAL",

&nbsp;           "strokes": null,

&nbsp;           "strokeWeight": null,

&nbsp;           "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/xs",

&nbsp;           "paddingLeft": "breakpoints/wel/sem/spacingStatic/pinchHorizontal/md",

&nbsp;           "paddingRight": "breakpoints/wel/sem/spacingStatic/pinchHorizontal/md",

&nbsp;           "paddingTop": 0,

&nbsp;           "paddingBottom": 0

&nbsp;         }

&nbsp;       },

&nbsp;       "grey-background": {

&nbsp;         "parent": "root"

&nbsp;       },

&nbsp;       "table-row": {

&nbsp;         "parent": "root"

&nbsp;       },

&nbsp;       "content": {

&nbsp;         "parent": "root"

&nbsp;       },

&nbsp;       "text": {

&nbsp;         "parent": "content"

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "propConfigurations": {

&nbsp;           "icon": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), type=accordion",

&nbsp;     "configuration": {

&nbsp;       "type": "accordion"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "children": \[

&nbsp;           "accordion"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "primaryAxisAlignItems": "MIN",

&nbsp;           "counterAxisAlignItems": "MIN",

&nbsp;           "layoutMode": "VERTICAL",

&nbsp;           "strokes": null,

&nbsp;           "strokeWeight": null,

&nbsp;           "itemSpacing": 0,

&nbsp;           "paddingLeft": 0,

&nbsp;           "paddingRight": 0,

&nbsp;           "paddingTop": 0,

&nbsp;           "paddingBottom": 0

&nbsp;         }

&nbsp;       },

&nbsp;       "accordion": {

&nbsp;         "parent": "root",

&nbsp;         "propConfigurations": {

&nbsp;           "appendix": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "propConfigurations": {

&nbsp;           "icon": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=tablet (768-1023), type=title",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "tablet (768-1023)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 704,

&nbsp;           "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/md"

&nbsp;         }

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FIXED",

&nbsp;           "width": 220

&nbsp;         },

&nbsp;         "propConfigurations": {

&nbsp;           "icon": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "accordion": {

&nbsp;         "propConfigurations": {

&nbsp;           "appendix": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-sm (1024-1279), type=title",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-sm (1024-1279)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "children": \[

&nbsp;           "table-row"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "width": 960,

&nbsp;           "primaryAxisAlignItems": "MIN",

&nbsp;           "counterAxisAlignItems": "MIN",

&nbsp;           "layoutMode": "VERTICAL",

&nbsp;           "itemSpacing": 0,

&nbsp;           "paddingLeft": "breakpoints/wel/sem/spacingStatic/pinchHorizontal/xl",

&nbsp;           "paddingRight": "breakpoints/wel/sem/spacingStatic/pinchHorizontal/xl",

&nbsp;           "paddingTop": 0,

&nbsp;           "paddingBottom": 0

&nbsp;         }

&nbsp;       },

&nbsp;       "table-row": {

&nbsp;         "parent": "root",

&nbsp;         "propConfigurations": {

&nbsp;           "columns": "7"

&nbsp;         }

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "propConfigurations": {

&nbsp;           "icon": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "accordion": {

&nbsp;         "propConfigurations": {

&nbsp;           "appendix": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-md (1280-1439), type=title",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-md (1280-1439)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "children": \[

&nbsp;           "table-row"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "width": 1212,

&nbsp;           "primaryAxisAlignItems": "MIN",

&nbsp;           "counterAxisAlignItems": "MIN",

&nbsp;           "layoutMode": "VERTICAL",

&nbsp;           "itemSpacing": 0,

&nbsp;           "paddingLeft": "breakpoints/wel/sem/spacingStatic/pinchHorizontal/xl",

&nbsp;           "paddingRight": "breakpoints/wel/sem/spacingStatic/pinchHorizontal/xl",

&nbsp;           "paddingTop": 0,

&nbsp;           "paddingBottom": 0

&nbsp;         }

&nbsp;       },

&nbsp;       "table-row": {

&nbsp;         "parent": "root",

&nbsp;         "propConfigurations": {

&nbsp;           "columns": "7"

&nbsp;         }

&nbsp;       },

&nbsp;       "title": {

&nbsp;         "propConfigurations": {

&nbsp;           "icon": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "accordion": {

&nbsp;         "propConfigurations": {

&nbsp;           "appendix": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[]

}

