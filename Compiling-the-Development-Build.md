# Building lightdm-webkit2-material2

## Dependencies
Make sure you have the following installed on your system and accessible in your path before continuing.
* [NodeJS](https://wiki.archlinux.org/index.php/Node.js)
* [NPM](https://wiki.archlinux.org/index.php/Node.js#Node_Packaged_Modules)

## Build procedure
#### 1. Clone this repository.
  ```
  git clone https://github.com/FallingSnow/lightdm-webkit2-material2.git
  ```

#### 2. Change directories to the cloned repository.
  ```
  cd lightdm-webkit2-material2
  ```

#### 3. Install dependencies.
  ```
  npm install
  ```

#### 4. Build theme.

  You can either build the theme for usage in ligthdm-webkit2-greeter or run the theme in development mode on your web browser. Either

  * **build the theme for usage with lightdm-webkit2-greeter**
    ```
    npm run build
    ```
    This will result in a build directory containing the theme.

  * **run the theme in developer mode**
    ```
    npm run dev
    ```
    Open your browser and navigate to [http://localhost:8080](http://localhost:8080).

#### 5. Package (Optional)
   ```
   npm run pack
   ```
   This creates a `.tar.gz` in the root directory containing the theme. It basically tars the build directory and compresses it.

If you have trouble building the theme please open an issue.