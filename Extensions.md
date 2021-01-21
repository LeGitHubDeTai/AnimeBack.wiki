# <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/joypixels/257/flag-united-kingdom_1f1ec-1f1e7.png" width="2%"> ENGLISH
Welcome to the Extensions page!

you have several extensions available in the software:
- Clock
- GetFPS

you can create your own extensions

# <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/joypixels/257/flag-france_1f1eb-1f1f7.png" width="2%"> FRANÇAIS
Bienvenue sur la page Extensions!

vous avez plusieurs extension disponible dans le logiciel:
- Clock
- GetFPS

vous pouvez crée vos propre extensions

## Comment faire ?

### Sommaire :
[- Hiérarchie du dossier de l'extension](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#hi%C3%A9rarchie-du-dossier-de-lextension) <br/>
[- fichier extension.json](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#fichier-extensionjson) <br/>
[- fichier main.js](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#fichier-mainjs) <br/>
[- fichier icon.png](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#fichier-iconpng) <br/>
[- ExtensionAPI](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#extensionapi) <br/>
[- Cree une fenêtre](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#cree-une-fen%C3%AAtre) <br/>
[- Ajouter au menu Tray](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#ajouter-au-menu-tray) <br/>
[- Changer de fond d'écran](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#changer-de-fond-d%C3%A9cran) <br/>

### Hiérarchie du dossier de l'extension

voici comment organiser votre dossier pour crée votre extension !
```
.AnimeBack
   |
   |->extensions
   |    |
   |    |->extension-name
   |    |    |
   |    |    |->pages
   |    |    |    |
   |    |    |    |->css
   |    |    |    |    |
   |    |    |    |    |->index.css
   |    |    |    |
   |    |    |    |->js
   |    |    |    |    |
   |    |    |    |    |->index.js
   |    |    |    |
   |    |    |    |->index.html
   |    |    |    |
   |    |    |
   |    |    |->extension.json
   |    |    |->main.js
   |    |    |->icon.png
   |    |    |
```
[Sommaire](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#sommaire-) 

### fichier extension.json
c'est dans le fichier extension.json que vous devez renseigner le nom du fichier `main.js`
```json
{
    "name": "Example Extension",
    "author": "Tai Studio",
    "version": "1.0.0",
    "main": "main.js"
}
```
[Sommaire](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#sommaire-) 

### fichier main.js
dans votre fichier `main.js` vous devez **obligatoirement** avoir la fonction main 
```js
module.exports = {
    main(ExtensionAPI) {
       //suite de votre code
    }
}
```
[Sommaire](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#sommaire-) 

### fichier icon.png
ce fichier dois être en 16x16px pour être compatible avec AnimeBack
[Sommaire](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#sommaire-) 

### ExtensionAPI
```js
ExtensionAPI['ExtensionKit'];   //expliquer plus bas
ExtensionAPI['ipcMain'];        //
ExtensionAPI['screen'];         //
ExtensionAPI['dir'];            //renvoie les dossier de votre extension
```

```js
console.log(ExtensionAPI);
//renvoie
// {
//     ExtensionKit: {
//       main: [Function: main],
//       createWindow: [Function: createWindow],
//       Tray: [Function: Tray],
//       reloadTray: [Function: reloadTray],
//       wallpaperExtend: [Function: wallpaperExtend]
//     },
//     ipcMain: IpcMainImpl {
//       _events: [Object: null prototype] {
//         error: [Function],
//         __ELECTRON_LOG_IPC_default__: [Function],
//         changebg: [Function],
//         optionCustom: [Function],
//         optionCustomURL: [Function],
//         optionCustomDelete: [Function],
//         optionOpenFolderExtensions: [Function],
//         downloadExtension: [Function],
//         removeExtension: [Function],
//         unloadExtension: [Function],
//         optionClock: [Function]
//       },
//       _eventsCount: 11,
//       _maxListeners: undefined,
//       _invokeHandlers: Map {},
//       handle: [Function],
//       handleOnce: [Function],
//       [Symbol(kCapture)]: false
//     },
//     screen: {},
//     dir: {
//       folder: 'AppData/Roaming/.AnimeBack/extensions/extension-name',
//       config: 'AppData/Roaming/.AnimeBack/extensions/.config/Extension Name'
//     }
// }
```
[Sommaire](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#sommaire-) 

### ExtensionAPI['ExtensionKit']
```js
ExtensionAPI['ExtensionKit'].createWindow();
ExtensionAPI['ExtensionKit'].Tray();
ExtensionAPI['ExtensionKit'].wallpaperExtend();
```
[Sommaire](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#sommaire-) 

### Cree une fenêtre
vous pouvez crée des fenêtre personnalise pour votre menu options ou autre !
```js
ExtensionAPI["ExtensionKit"].createWindow("Fichier HTML", "URL", "width", "height", "frame", "autoHideMenuBar", "resize", "nodeIntegration", "skipTaskbar", "iconFile", "alwaysOnTop", "BackgroundColor", "transparent", "Pos");
//Exemple
ExtensionAPI["ExtensionKit"].createWindow(ExtensionAPI["dir"].folder + "/pages/index.html", null, 640, 480, true, true, false, true, false, ExtensionAPI["dir"].folder + "/icon.png");
```
[Sommaire](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#sommaire-) 

### Ajouter au menu Tray
```js
ExtensionAPI["ExtensionKit"].Tray("Example Extension", [{label: 'OTHERS',type: 'normal',click: () => {
   console.log('Hello Wordl !');
}}]);
```
[Sommaire](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#sommaire-) 

### Changer de fond d'écran
```js
//arg = url/path
//arg1 = screen number
ExtensionAPI["ExtensionKit"].changeWallpaper(arg, arg1);
```
[Sommaire](https://github.com/LeGitHubDeTai/AnimeBack/wiki/Extensions#sommaire-) 