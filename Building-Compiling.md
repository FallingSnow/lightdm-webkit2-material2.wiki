### Building lightdm-webkit2-material2

#### Dependencies
* [NodeJS](https://wiki.archlinux.org/index.php/Node.js)
* [NPM](https://wiki.archlinux.org/index.php/Node.js#Node_Packaged_Modules)

#### Build procedure
1. Clone this repository.
  ```
  git clone https://github.com/FallingSnow/lightdm-webkit2-material2.git
  ```

2. Change directories to the cloned repository.
  ```
  cd lightdm-webkit2-material2
  ```

3. Install dependencies.
  ```
  npm install
  ```

4. Build theme.
  ```
  npm run build
  ```

This will result in both a build directory containing the theme and a `.tar.gz` in the root directory containing the theme.

If you have trouble building the theme please open an issue.