# Solution Overview

### Main (src/index.ts)

This is the main entry point of the solution.

### SharePoint Assets (src/cfg.ts)

This component contains the information for creating the webpart.

### WebPart (src/wp.ts)

This component will create an instance of the webpart.

### Document View (src/docView.ts)

This component will render the files as Bootstrap cards. Hovering over a card will display a callout with preview document.

### Global Variables (src/strings.ts)

This file contains the dynamic variables referenced by the code. The ```SolutionUrl``` is the important property to update.

### [[Next Step|Step 2]]