### [[Previous Step|Step 2]]

# WebPart (src/wp.ts)

The webpart will inherit the "List WebPart" from the [gd-sprest-bs](http://dattabase.com/extras/bs/webparts/list/) library.

### Element ID References

The ```elementId``` and ```cfgElementId``` are referenced from the global variables. These are the refrences set in the ```src/cfg.ts``` webpart configuration.

### Edit Form

The edit form configuration will be updated to set the list query to filter for document libraries only.

### oData Query

The oData query will be set for the library to include the file information.

### Render Items Event

The items rendering event will create the ```Document View``` component, sending the element to render the document view to and the list item information.

```ts
import { SPTypes, Types, WebParts } from "gd-sprest-bs";
import { DocView } from "./docView";
import Strings from "./strings";

// Library Item
export interface ILibraryItem extends Types.SP.ListItemOData { }

/**
 * WebPart
 */
export const WebPart = () => {
    // Create the list webpart
    return WebParts.WPList({
        elementId: Strings.AppElementId,
        cfgElementId: Strings.AppElementId + "Cfg",
        editForm: {
            // Filter the webpart configuration to only query for document libraries
            listQuery: {
                Filter: "BaseTemplate eq " + SPTypes.ListTemplateType.DocumentLibrary
            }
        },
        // Set the list query to include the appropriate file information
        odataQuery: {
            Expand: ["File"],
            Select: ["Id", "File/Name", "File/ServerRelativeUrl", "File/Title", "File/UniqueId"],
            GetAllItems: true,
            Top: 5000
        },
        onRenderItems: (wpInfo, items: Array<ILibraryItem>) => {
            // Parse the items
            new DocView(wpInfo.el, items)
        }
    });
}
```

### [[Next Step|Step 4]]