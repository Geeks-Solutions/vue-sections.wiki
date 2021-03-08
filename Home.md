# You wish to contribute to vue-sections

1. Please fork the project
2. `npm install` to install node modules (⚠️ if you are using npm v7, run `npm i --legacy-peer-deps` to avoid loading peer deps)
3. `npm run build` to build the library using rollup
4. If you want to test your changes locally you can run: `npm run serve`

# Setting up a new host project to include the library in dev

To test the library you should create a new vue project and set it up:

1. `vue.config.js:`
   ```
   module.exports = {
       devServer: {
           host: 'url of your project on sections.geeks.solutions/login',
           https: true
       },
       chainWebpack: config => config.resolve.symlinks(false)
   };
   ```
2. `package.json`
   ```
   dependencies:{
       "vue-sections": "file://{local_path_of_your_vue_section_project}"
   }
   ```
   Note: Make sure to run the following command after this adjustment `npm install @geeks-solutions/vue-sections`
3. `Library setup`   
Follow the setup instruction on Readme
4. `config`  
If you want to make adjustments on how project specific components are handled by the library, following the setup to configure the config folder and put components there