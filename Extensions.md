**Extensions** act as a pipeline of middlewares independent from your web-server itself, think of it as a way to define tasks, that you can later attach to specified events in the **nodearch** lifecycle with a specified order as well as easy to share with your team and the open source community.

### Extension Events:
you simply provide callback functions to be called on specific events.

- before: it'll be eventually called **once** just right after the configuration loading.
- after: it'll be called **once** after finishing all nodearch related tasks, and just right before the web server starts. 
- component: it'll be called during the nodearch loader tasks, **once per component**.

### Code Sample:
your extension could be exist in it's own directory with multiple linked node modules or just a single file, either should be exist in the extensions directory in your nodearch app.

note: if you decided that your extension is big enough to put in a seperate directory, you should follow npm conventions, like setting the main script in your package.json or using the index.js file name for the main module.

