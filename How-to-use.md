To use title bar in any electron project you need to follow below steps:

# 📎 Intalling
To install the project just run:
```
npm i custom-electron-titlebar
```
<sub>Make sure the version is the latest stable.</sub>

# 🛠️ Usage
To implement the basic title bar do the following depending on the language you are using:
## Typescript
```ts
import { Titlebar } from "custom-electron-titlebar";

const titlebar = new Titlebar({
    backgroundColor: Color.fromHex("#eee"),
    onMinimize: () => ipcRenderer.send('window-minimize'),
    onMaximize: () => ipcRenderer.send('window-maximize'),
    onClose: () => ipcRenderer.send('window-close'),
    isMaximized: () => ipcRenderer.sendSync('window-is-maximized')
});
```

## Javascript
```js
const customTitlebar = required("custom-electron-titlebar");

const titlebar = new customTitlebar.Titlebar({
    backgroundColor: customTitlebar.Color.fromHex("#eee"),
    onMinimize: () => ipcRenderer.send('window-minimize'),
    onMaximize: () => ipcRenderer.send('window-maximize'),
    onClose: () => ipcRenderer.send('window-close'),
    isMaximized: () => ipcRenderer.sendSync('window-is-maximized')
});
```

**It is important that the implementation of the title bar is done in the preload.js file, right inside the method**
```js
window.addEventListener('DOMContentLoaded', () => {
// Title bar implemenation
});
```

Since it was migrated to IPC, the methods for each title bar action and menu action need to be added.<br>
*This is just an example as you can do it to your liking*

```js
onMinimize: () => ipcRenderer.send('window-minimize'),
onMaximize: () => ipcRenderer.send('window-maximize'),
onClose: () => ipcRenderer.send('window-close'),
isMaximized: () => ipcRenderer.sendSync('window-is-maximized')
```

Therefore in your main file, you must create the necessary ipcMain methods. For example:
```js
ipcMain.on('window-minimize', function (event) {
  BrowserWindow.fromWebContents(event.sender).minimize();
})

ipcMain.on('window-maximize', function (event) {
  const window = BrowserWindow.fromWebContents(event.sender);
  window.isMaximized() ? window.unmaximize() : window.maximize();
})

ipcMain.on('window-close', function (event) {
  BrowserWindow.fromWebContents(event.sender).close()
})

ipcMain.on('window-is-maximized', function (event) {
  event.returnValue = BrowserWindow.fromWebContents(event.sender).isMaximized()
})
```