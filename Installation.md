## Installation process
### For development:
Go to _**ClientWeb**_ directory and install all dependency and dev-dependency packages with `npm install`
### For production:
Go to _**ClientWeb**_ directory and install just dependency packages with `npm install -S`

***

*Remark(**FIXED here: https://github.com/AndreyAttr/Evo/issues/46, doesn't exist anymore**): There will be **Error: Cannot find module 'E:\Evo_Desktop\ClientWeb\webpack.config.js'** connected with the fact that this webpack.config.js file absent into repository. But TypeScript files still transpile to JS. So, till it won't be fixed - add some 'space' into that webpack.config.ts file and webpack.config.js will be created*.
The same fix should be provided for *Webpack/webpack.common.config.ts and webpack.dev.config.ts*. After that Webpack start build the project