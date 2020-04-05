### [[Previous Step|Step 4]]

# Demo

### Upload Solution Assets

Upload the ```dist/sp-docview.js``` file to the ```SolutionUrl``` location in the ```src/strings.ts``` file.

### Create the WebPart

#### 1) Access the browser console window (F-12 or Ctrl+Shift+I)

#### 2) Reference the solution

```var s=document.createElement("script"); s.src="/sites/dev/siteassets/sp-examples/sp-docview.js"; document.head.appendChild(s);```

#### 3) Install the solution

The global variable name was defined in the ```src/strings.ts``` file.

```DocView.Configuration.install();```

![Install](images/install.png)

### Solution

![Solution](images/demo.png)


### Remove the WebPart

#### 1) Access the browser console window (F-12 or Ctrl+Shift+I)

#### 2) Reference the solution

```var s=document.createElement("script"); s.src="/sites/dev/siteassets/sp-examples/sp-docview.js"; document.head.appendChild(s);```

#### 3) Install the solution

The global variable name was defined in the ```src/strings.ts``` file.

```DocView.Configuration.uninstall();```

![Install](images/uninstall.png)
