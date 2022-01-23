<p align="center">🔴<b>IMPORTANT The menu attribute is no longer present. Can not be used <code>menu:</code> on <code>Titlebar({</code></b></p><br/>

To implement a menu to title bar you need to follow below steps:

## Create or use default

You can create your own menu, using the electron documentation, and you need to add it in the main file of your application.

For example:

### main.js or main.ts
```js
const template = [
  {
    label: 'File',
    submenu: [
      {
        label: 'New window',
        accelerator: 'Ctrl+N'
      },
      {
        label: 'Exit',
        accelerator: 'Alt+F4',
        role: isMac ? 'close' : 'quit'
      }
    ]
  },
  {
    label: 'Help',
    submenu: [
      {
        label: 'Help',
        accelerator: 'F1',
        click: async () => {
          const { shell } = require('electron')
          await shell.openExternal('https://electronjs.org')
        }
      },
      {
        label: 'About us',
        click: async () => {
          const { shell } = require('electron')
          await shell.openExternal('https://electronjs.org')
        }
      }
    ]
  }
]
```

In the method: whenReady() add before `createWindow()`
```js
const menu = Menu.buildFromTemplate(template)
Menu.setApplicationMenu(menu)
```
And on main file add
```js
ipcMain.on('request-application-menu', function (event) {
  const menu = Menu.getApplicationMenu();
  const jsonMenu = JSON.parse(JSON.stringify(menu, parseMenu()));
  event.sender.send('titlebar-menu', jsonMenu);
});

ipcMain.on('menu-event', (event, commandId) => {
  const menu = Menu.getApplicationMenu();
  const item = getMenuItemByCommandId(commandId, menu);
  item?.click(undefined, BrowserWindow.fromWebContents(event.sender), event.sender);
});

// Parse menu to send it to the title bar
const parseMenu = () => {
  const menu = new WeakSet();
  return (key, value) => {
    if (key === 'commandsMap') return;
    if (typeof value === 'object' && value !== null) {
      if (menu.has(value)) return;
      menu.add(value);
    }
    return value;
  };
}

// Gets the menu item on click
const getMenuItemByCommandId = (commandId, menu = Menu.getApplicationMenu()) => {
  let menuItem;
  menu.items.forEach(item => {
    if (item.submenu) {
      const submenuItem = getMenuItemByCommandId(commandId, item.submenu);
      if (submenuItem) menuItem = submenuItem;
    }
    if (item.commandId === commandId) menuItem = item;
  });

  return menuItem;
};
```

### preload.js or preload.ts
```js
let titlebar;  // define here

window.addEventListener('DOMContentLoaded', () => {
  titlebar = new cet.Titlebar({
    backgroundColor: cet.Color.fromHex("#eee"),
    onMinimize: () => ipcRenderer.send('window-minimize'),
    onMaximize: () => ipcRenderer.send('window-maximize'),
    onClose: () => ipcRenderer.send('window-close'),
    isMaximized: () => ipcRenderer.sendSync('window-is-maximized'),
    onMenuItemClick: (commandId) => ipcRenderer.send('menu-event', commandId)  // Add this for click action
  });

  ipcRenderer.send('request-application-menu');  // Add this for request menu
})

ipcRenderer.on('titlebar-menu', (event, menu) => {
  titlebar.updateMenu(menu)  // Add this for update menu
})
```