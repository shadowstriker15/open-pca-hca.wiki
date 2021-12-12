With Electron, there are two processes to keep in mind. There is the main process, which can be seen in `background.ts`, and the render processes, which we control with the preload files.

The renderer processes are located in the preload files. `preload.ts` is the main preload file with `workerPreload.ts` being used as a worker process to imitate multi threading. The renderer process in `preload.ts` requests a CPU intensive task from the worker process and listens from main for the response. Without this pseudo multi threading approach, the application will become unresponsive because the main process will do all the heavy computations by itself.
Ex:

`preload.ts` - Any time `window.session.readPredictMatrix` is called, background.ts will receive the message
```ts
contextBridge.exposeInMainWorld('session', {
    readPredictMatrix: (session: session, dimensions: number, normalize_type: Normalize) => ipcRenderer.invoke('session:readPredictMatrix', session, dimensions, normalize_type)
})
```
`background.ts` - The main process will relay preload's message to the worker process
```ts
ipcMain.handle('session:readPredictMatrix', (event, passedSession, dimensions, normalize_type) => {
  // Request worker process to process request
  if (workerWin) workerWin.webContents.send('message-from-main', { command: 'readPredictMatrix', payload: { passedSession, dimensions, normalize_type } });
})
```

`workerPreload.ts` - The worker process will receive main's message, which initially originated from the primary renderer process. The worker process will execute the task and send the response back to the main process, which will be sent to the renderer who originally requested the task.
```ts
ipcRenderer.on('message-from-main', async (event, arg) => {
    // Perform requested command from main process
    let payload = arg.payload;
    let command = arg.command;

    if (command == 'readPredictMatrix') {
        const session = new Session(payload.passedSession);
        return composeResponse(command, { traces: await session.readPredictMatrix(payload.dimensions, payload.normalize_type) });
    }
```

`App.vue` - The primary renderer will listen for a worker process response to handle the response.
```ts
    // Listens for the main process to send a worker process response
    window.main.listen("worker-response", (event, arg) => {
      let command = arg.command;
      let payload = arg.payload;

      const routerView = this.$refs.routerView as VueComponent;
      if (command == "readPredictMatrix") {
          // Create PCA graph using data received from worker window
          if (routerView) {
            const pcaWrapper = routerView.$refs.pcaWrapper as VueComponent;
            pcaWrapper?.createGraph(payload.traces);
          }
      }
    }
```
