[webpack官网](https://webpack.github.io)

`var webpack = require('webpack');`
`//提取css插件`
`var ExtractTextPlugin = require("extract-text-webpack-plugin");`
`var path = require('path');`

`//打包的文件`
`var entry = {};`
`//bh 打包出来的文件名`
`entry["bh"] = ["./src/test.js"];`

`module.exports = {`
  `entry: entry,`

  `resolve: {`
    `extensions: ['', '.js', '.jsx']`
  `},`

  `output: {`
    `path: path.join(process.cwd(), 'dist'),`
    `filename: '[name].js'`
  `},`

  `module: {`
    `loaders: [{`
      `test: /\.jsx?$/,`
      `exclude: /node_modules/,`
      `loader: 'babel',`
      `query:{`
        `//解除babel对文件大小的限制`
        `"compact": false,`
        `//编译js或jsx文件所需要babel的插件`
        `"presets": ["react", "es2015", "stage-0", "stage-1", "stage-2", "stage-3"]`
      `}`
    `}, {`
      `test: /\.json$/,`
      `loader: 'json-loader'`
    `}, {`
      `test: /\.less$/,`
      `loader: ExtractTextPlugin.extract(`
          `'style-loader',"css-loader!less-loader"`
      `)`
    `}, {`
      `test: /\.css$/,`
      `loader: ExtractTextPlugin.extract(`
          `'style-loader', 'css-loader'`
      `)`
    `}]`
  `},`

  `//将提取出来的css写入bh.css`
  `plugins: [`
    `new ExtractTextPlugin('[name].css')`
  `],`
  `//生产map文件`
  `devtool: 'source-map'`
`};`

# 安装环境依赖

`{`
  `"name": "bh_react",`
  `"version": "1.0.0",`
  `"description": "",`
  `"main": "gulpfile.js",`
  `"dependencies": {`
    `"babel-preset-es2015": "^6.1.18",`
    `"babel-preset-react": "^6.1.18",`
    `"babel-preset-stage-0": "^6.1.18",`
    `"babel-preset-stage-1": "^6.1.18",`
    `"babel-preset-stage-2": "^6.1.18",`
    `"babel-preset-stage-3": "^6.1.18",`
    `"css-loader": "^0.23.0",`
    `"extract-text-webpack-plugin": "^0.9.1",`
    `"json-loader": "^0.5.3",`
    `"less": "^2.5.3",`
    `"less-loader": "^2.2.1",`
    `"react-dom": "^0.14.2",`
    `"style-loader": "^0.13.0",`
    `"webpack": "^1.12.6",`
    `"gulp": "^3.9.0"`
  `},`
  `"devDependencies": {},`
  `"scripts": {`
    `"test": "echo \"Error: no test specified\" && exit 1"`
  `},`
  `"author": "",`
  `"license": "ISC"`
`}`