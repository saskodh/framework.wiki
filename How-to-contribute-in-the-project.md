## Setting up the project
- git clone https://github.com/saskodh/framework.git // clone the project from GitHub
- cd framework // go inside the project folder
- make sure you have NodeJS v6.x.x installed with NPM (having the latest versions of NodeJS and NPM is preferred)
- npm install // install the dependencies
- npm run build // run the build (from shell, in windows cmd will fail)	

After a successful build the files will be compiled in the ./dist directory. Before you start touching files it's recommended to start the TypeScript compiler in 'watch' mode with the provided tsconfig.json.
- tsc -w 
- or enable TypeScript compiler from your IDE (ex. WebStorm)
		
Probably at the same time you would want to test the code in a separate npm project that declares the framework as a dependency (and that's also recommended). To be able to do that we need to declare the framework project as local npm dependency. We can do that with running the following commands:
- cd ./framework/dist/src
- npm link
- cd ./framework-showcase
- npm link @sklechko/framework
		
## How to start the showcase project:
- git clone https://github.com/saskodh/framework-showcase.git // clone the project from GitHub
- cd framework-showcase // go inside the project folder
- npm install
- typings install // run first: 'npm i typings -g' in case you don't have typings installed globally
- npm link @sklechko/framework
- npm run start