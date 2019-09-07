# Requirements

1. [Node.js](https://nodejs.org/en/).
2. Warcraft III 1.31.0 or greater.

# Installation

1. Clone the repository and cd to the project root.

```
git clone https://github.com/triggerhappy187/wc3-ts-template.git
cd wc3-ts-template
```

2. Install the node dependencies.

```
npm install
```
3. Configure ceres by editing `ceres.toml` and making sure `wc3_start_command` properly points to your game executable.

# Build and Test

We can build the map first to make sure there are no errors.

```
npm run build
```

When successful, the terminal output should be similar to the text below.

```
[INFO] -> building map script for map.w3x
[INFO] -> finished building map map.w3x
```

Now, we can test the map. Warcraft III should load up the map automatically after typing in the command.

```
npm run test
```