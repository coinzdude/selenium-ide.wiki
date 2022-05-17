# Key pages
| Page | Description |
| ----------- | ----------- |
| src\browser\windows\ProjectEditor\renderer.tsx  | Project Editor tabs |
| src\browser\windows\ProjectEditor\tabs\Tests\TestCommandRow.tsx| Draws one command |
| src\browser\windows\ProjectEditor\components\Tests\TestCommandTable.tsx | outer 'table' of commands |
| src\browser\windows\ProjectEditor\components\Tests\TestCommandList.tsx | outer 'list' of commands |
| src\browser\windows\ProjectEditor\components\Project\ProjectTab.tsx | Config / User prefs, project level settings |
| src\browser\windows\ProjectEditor\renderer.tsx | owns the three tabs, test commands, suite, config |
| src\browser\windows\ProjectEditor\components\Suites\AvailableSuiteTestList.tsx | the list of suites |
|src\browser\windows\ProjectEditor\components\Suites\CurrentSuiteTestList.tsx|list of tests in selected suite |
|src\browser\windows\ProjectEditor\tabs\Tests\TestCommandEditor.tsx|editor for the command properties|
|src\main\session\controllers\Projects\index.ts| main project events, new, load, save, unload |
|src\main\session\controllers\Windows\index.ts| app/window lifecycle, onProjectLoaded, initializePlaybackWindow |
|src\main\index.ts|app start, close events|
|src\main\store\index.ts| storage, persistent user and project prefs | 

# Developer notes about the "mutators"
mutator, is effectively shared ‘how do we manipulate the shared state if this api call succeeds’
browser is specific to the web frontend ‘how do we execute this api call from the client’
main is specific to the server frontend ‘how do we execute this api call on the server’. Its default is that it dereferences the corresponding method on session and calls that.

Here are various notes that other developers may find useful. If not, I will just collect these for myself! :-)

# Live debugging
Sometimes it can be challenging to get at the 'dev tools' to see what is being drawn. You can use a browser while the electron app is running, and go to
https://localhost:8315, this will show you an interactive view of your app which can more forcibly get into console.

# "Windows Management"
Adding methods and invoking them.  Say you want to have a new "View" menu in the project editor that calls a window cleanup method.  
To add the menu item, src\main\session\controllers\Menu\menus\projectView.ts
add some menu item like
```ts
    {
      accelerator: 'CommandOrControl+P',
      label: 'Reset Playback Windows',
      click: async () => {
        await session.windows.initializePlaybackWindow()
      }
    }
```
The above initializePlaybackWindow() is defined within src\main\session\controllers\Windows\index.ts
and the method could be like 
```ts
  async initialiizePlaybackWindow()
  {
        this.playbackWindows.forEach((bw) => {
          if (!bw.closable) {
            bw.closable = true
          }
          bw.close()
        })

        await this.close(playbackWindowName)
        await this.open(playbackWindowName)
        const playbackWindow = await this.get(playbackWindowName)
        this.handlePlaybackWindow(playbackWindow)
  }
```

# Interjecting into the 'Play' process
Say, you want to confirm a playback window exists when play is initiated. 
From src/main/session/controllers/Driver/index.ts ,   
async onPlaybackStart({ driver }: WebDriverExecutor) {


```ts
if (!playbackWindow) {
  await this.session.windows.open('playback-window')
  playbackWindow = this.session.windows.get('playback-window')
}
```

Because the above is a shared function, we can also move it to session/controllers/windows

# Commands
src\browser\windows\ProjectEditor\components\Tests\TestCommandRow.tsx

# Styling
https://mui.com/material-ui/getting-started/installation/

# App initialization and drawing
src/main/session/controllers/Windows/index.ts 
~ line 31: windowLoaderFactoryMap

## This starts the webdriver process
src/main/session/controllers/System/index.ts
Line 10

When you say window.open, it uses that windowLoaderFactoryMap, which uses the name to do the loading

TabPanel is a component that only renders if the tab matches

## what controls the initially loaded and selected side file and command number:
src/api/commands/projects/load.ts
Line 20

