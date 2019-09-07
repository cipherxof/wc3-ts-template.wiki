# Information

After you finish setting up your environment ([Getting Started](https://github.com/triggerhappy187/wc3-ts-template/wiki/Getting-Started)) and have played with the code a bit, you will probably want to edit or change the map. You can work on your map in the World Editor while coding in TypeScript with an external editor at the same time. The way this works is with a new feature that was introduced in patch 1.31.0 which allows you to save a map as a folder instead of an archive.

## (Optional) Replace the Default Map

If you wish to use your own map you can delete the one that this template comes with by default (`maps/map.w3x`). Delete the entire `map.w3x` folder.

Now, open the map you want to edit in the latest World Editor. Once open you will want to go to `File > Save Map As...`, then change the file type to `Warcraft III Scenario Folder - Expansion`.

Finally, save the map in the `maps` folder where the old map used to be, and use the same name (`map.w3x`).

## World Editor Integration

Before we do anything with the World Editor we will want to run a watch script that will automatically generate definitions for globals that the editor generates, such as regions, cameras, or preplaced units. To do this, it's very simple.

```
npm run dev
```

Once you run that command you should see some output like the text below.

```
[build:defs] [nodemon] clean exit - waiting for changes before restart
```

This means the watcher is running successfully and will generate the definitions for you.

Now, we can open the map in the editor by dragging the map folder (`map.w3x`) onto the World Editor window. Once it's open you are free to make any changes. The only difference is you don't use the Test Map button to test your map, instead we type `npm run test` in the terminal. Any triggers you write in GUI will also ultimately be compiled to TypeScript.