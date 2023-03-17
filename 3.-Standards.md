## Naming Conventions
### Site Repositories
We use the repo naming convention `colbycommunications/[site-name]-site`

### NPM Packages / UI components
We use the repo naming convention `colbycommunications/colby-[component-name]-component`

### Wordpress Plugins
We use the repo naming convention `colbycommunications/colby-[plugin-name]-plugin`

### Wordpress Themes
We use the repo naming convention `colbycommunications/colby-[theme-name]-theme`

## Package Structure
We want to standardize our package structure at Colby, at a basic level, so that our package code is predictable. This is to prevent a future developer from thinking "where is this file?", "where would the previous developer have put x?".

**Standards TBD. More coming soon.**

## Testing
### PHPUnit
We use [PHPUnit](https://phpunit.de/) for our PHP unit testing. To take advantage of automated unit test runs, please try to put PHP unit tests in the /tests directory of the repo.

**Note:** Test files for PHPUnit need to be uppercase.

### Jest
We use [Jest](https://jestjs.io/en/) for our JS unit testing. You can find the Jest config inside the colby-package package: https://github.com/ColbyCommunications/colby-package.

### Locust
We use [Locust](https://locust.io/) to load test our sites. To set up and install see [here](http://docs.locust.io/en/stable/installation.html).

## Code
Below you'll find guidelines and configurations for how to write consistent code when developing for Colby. It is important that our code is easily readable and predictable to facilitate collaboration

### PHP Code
#### PHPCS 
We use [PHPCS](https://github.com/squizlabs/PHP_CodeSniffer) library for PHP linting. Our common ruleset can be found below:
```
<?xml version="1.0"?>
<ruleset name="colby-plugin">
    <config name="ignore_warnings_on_exit" value="1"/>
    <config name="show_progress" value="1"/>
    <config name="colors" value="1"/>
    
    <rule ref="WordPress"></rule>
	<rule ref="WordPress-VIP-Go"></rule>
​
    <exclude-pattern>node_modules</exclude-pattern>
    <exclude-pattern>vendor</exclude-pattern>
    <exclude-pattern>tests</exclude-pattern>
</ruleset> 
```

#### PHPCBF
We use [PHPCBF](https://github.com/squizlabs/PHP_CodeSniffer/wiki/Fixing-Errors-Automatically) to format PHP code. In a package that has colby-package as a dependency, you can run npm run format to format both PHP and JS.

### Javascript Code
#### React
Currently, we are a React preferred shop. Except for certain types of use cases, React more than fits our needs for javascript work and UI building.

#### ESLint
We have a ESLint ruleset for Colby's JS code. The ruleset is as follows.
```
module.exports = {
    parser: 'babel-eslint',
    parserOptions: {
        ecmaVersion: 6,
        sourceType: 'module',
        ecmaFeatures: {
            jsx: true,
            modules: true,
            experimentalObjectRestSpread: true,
        },
    },
    extends: [
        'eslint:recommended',
        'airbnb',
        'prettier',
        'prettier/react',
        'plugin:jsx-a11y/recommended',
        'plugin:import/errors',
        'plugin:import/warnings',
        'plugin:jest/recommended',
        'plugin:react/recommended',
    ],
    rules: {
        'comma-dangle': [
            2,
            {
                arrays: 'always-multiline',
                objects: 'always-multiline',
                imports: 'always-multiline',
                exports: 'always-multiline',
                functions: 'ignore',
            },
        ],
        'react/jsx-uses-vars': 1,
        'react/jsx-indent': ['error', 4],
        'react/jsx-indent-props': ['error', 4],
        'react/display-name': 1,
        quotes: ['error', 'single'],
        'jsx-quotes': ['error', 'prefer-double'],
        'no-unused-vars': 'warn',
        'no-console': ['error', { allow: ['warn', 'error', 'info'] }],
        'no-unexpected-multiline': 'warn',
        'arrow-body-style': [
            'error',
            'as-needed',
            { requireReturnForObjectLiteral: true },
        ],
        'react/prefer-stateless-function': 0,
        'import/extensions': 'ignorePackages',
        'react/jsx-filename-extension': [1, { extensions: ['.js', '.jsx'] }],
        'no-undef': 0,
        'no-plusplus': 0,
    },
};
```
For convenience we've combined all linting rules into a single package, `colby-eslint`
[https://github.com/ColbyCommunications/colby-eslint](https://github.com/ColbyCommunications/colby-eslint)

#### Prettier
We use prettier to help format our code when developing, as well as in an automated process run before the code reaches git. Here is our prettierConfig file:
```
module.exports = {
    printWidth: 100,
    tabWidth: 4,
    singleQuote: true,
    trailingComma: 'es5',
};
```
**Note:** It is helpful to have the same prettier config in your editor as we have in the automated process. If you want to see how to configure your editor, see  section.

## Bundling/Compiling Assets
We as a college have decided to use [webpack ](https://webpack.js.org/)as our bundler of choice. That is not to say that some legacy code won't use something else, like parcel, grunt or gulp, but in general if we are developing new software that contains javascript, SCSS or assets to be compiled/bundled, we will try to use webpack.
At this point, we're exploring [Laravel Mix](https://github.com/laravel-mix/laravel-mix) as a simplified abstraction for common webpack configuration with hopes that it can be our go-to for webpack configuration going forward. The reason for this is that it has a simple and intuitive syntax and covers the majority of cases we will need.
Older documentation below:

### Wordpress
With WordPress, all functionality is broken up into plugins and themes, so each theme and plugin needs to have its own `webpack.config.js` file, if required. Below is an example of working config file for WordPress themes/plugins:
```
const webpack = require('webpack');
const path = require("path");
const autoprefixer = require("autoprefixer");
const WebpackNotifierPlugin = require("webpack-notifier");
const CleanWebpackPlugin = require("clean-webpack-plugin");
const TerserPlugin = require("terser-webpack-plugin");
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
const OptimizeCSSAssetsPlugin = require("optimize-css-assets-webpack-plugin");

const currentDir = path.resolve(process.cwd());


const postcssLoader = {
    loader: "postcss-loader",
    options: {
        plugins: () => [autoprefixer()]
    }
};

let config = {
    mode: "development",
    entry: {
        app: ["./src/index.js"]
    },
    output: {
        path: currentDir + '/dist',
    },
    module: {
        rules: [
            {
                test: /\.css$/,
                oneOf: [
                    {
                        resourceQuery: /^\?raw$/,
                        use: ["style-loader", "css-loader"]
                    },
                    {
                        loaders: [
                            "style-loader",
                            {
                                loader: "css-loader",
                                options: { modules: true, importLoaders: 2 }
                            },
                            postcssLoader,
                            "sass-loader"
                        ]
                    }
                ]
            },
            {
                test: /\.less$/,
                loaders: [
                    "style-loader",
                    "css-loader",
                    postcssLoader,
                    "less-loader"
                ]
            },
            {
                test: /\.scss$/,
                loaders: [
                    "style-loader",
                    "css-loader",
                    postcssLoader,
                    "sass-loader"
                ]
            },
            {
                test: /\.(jpg|png|gif|svg)$/,
                loaders: {
                    loader: "url-loader",
                    options: {
                        limit: 5000,
                        name: "[name]-[hash].[ext]"
                    }
                }
            },
            {
                test: /\.(ttf|eot|woff|woff2|mp3)$/,
                loaders: ["file-loader"]
            },
            {
                test: /\.js$/,
                exclude: /node_modules/,
                use: {
                    loader: "babel-loader",
                    options: {
                        cacheDirectory: true,
                        babelrc: false,
                        presets: [
                            require.resolve(
                                "@colbycommunications/babel-preset-colby"
                            )
                        ]
                    }
                }
            }
        ]
    },
    plugins: [
        // Clean build folder
        new CleanWebpackPlugin(),

        // Show notifications
        new WebpackNotifierPlugin()
    ],
    resolve: {
        modules: [
            "node_modules",
            path.resolve("./"),
            path.resolve("./node_modules")
        ],
        mainFields: ["browser", "main", "module"],
        extensions: [".js", ".json"]
    },
    optimization: {
        noEmitOnErrors: true
    }
};

if (process.env.NODE_ENV === "production") {
    config = {
        mode: "production",
       entry: {
            app: ["./src/index.js"]
        },
        output: {
            path: currentDir + '/dist',
        },
        module: {
            rules: [
                {
                    test: /\.js$/,
                    exclude: /node_modules/,
                    use: [
                        {
                            loader: "babel-loader",
                            options: {
                                cacheDirectory: true,
                                babelrc: false,
                                presets: [
                                    require.resolve(
                                        "@colbycommunications/babel-preset-colby"
                                    )
                                ]
                            }
                        }
                    ]
                },
                {
                    test: /\.scss$/,
                    use: [
                        MiniCssExtractPlugin.loader,
                        { loader: "css-loader", options: { minimize: true } },
                        postcssLoader,
                        "sass-loader"
                    ]
                },

                {
                    test: /\.css$/,
                    oneOf: [
                        {
                            resourceQuery: /^\?raw$/,
                            use: ["style-loader", "css-loader"]
                        },
                        {
                            loaders: [
                                MiniCssExtractPlugin.loader,
                                {
                                    loader: "css-loader",
                                    options: {
                                        modules: true,
                                        importLoaders: 2,
                                        minimize: true
                                    }
                                },
                                postcssLoader,
                                "sass-loader"
                            ]
                        }
                    ]
                },
                {
                    test: /\.(png|svg|jpg|gif)$/,
                    use: ["file-loader"]
                }
            ]
        },
        plugins: [
            // Clean build folder
            new CleanWebpackPlugin(),
            new MiniCssExtractPlugin({
                filename: "app.bundle.css"
            })
        ],
        resolve: {
            modules: [
                "node_modules",
                path.resolve("./"),
                path.resolve("./node_modules")
            ],
            mainFields: ["browser", "main", "module"],
            extensions: [".js", ".json"]
        },
        optimization: {
            noEmitOnErrors: true,
            minimizer: [
                new TerserPlugin({
                    parallel: true,
                    terserOptions: {
                        ecma: 6
                    }
                }),
                new OptimizeCSSAssetsPlugin({})
            ]
        }
    };
}

module.exports = config;
```

### Laravel
Laravel comes with all the scaffolding you need to build javascript components in react and bundle assets with webpack. Each Laravel app comes with a `webpack.mix.js` file where you can add your specific configuration. Here is an example of working config file:
```
const mix = require("laravel-mix");
const path = require("path");
const autoprefixer = require("autoprefixer");
const WebpackNotifierPlugin = require("webpack-notifier");
const CleanWebpackPlugin = require("clean-webpack-plugin");
const TerserPlugin = require("terser-webpack-plugin");
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
const OptimizeCSSAssetsPlugin = require("optimize-css-assets-webpack-plugin");

const currentDir = path.resolve(process.cwd());

/*
 |--------------------------------------------------------------------------
 | Mix Asset Management
 |--------------------------------------------------------------------------
 |
 | Mix provides a clean, fluent API for defining some Webpack build steps
 | for your Laravel application. By default, we are compiling the Sass
 | file for the application as well as bundling up all the JS files.
 |
 */

const postcssLoader = {
    loader: "postcss-loader",
    options: {
        plugins: () => [autoprefixer()]
    }
};

const sassLoader = {
    loader: "sass-loader",
    options: {
        includePaths: [
            path.resolve("."),
            path.resolve("./resources/assets/sass")
        ]
    }
};

let config = {
    mode: "development",
    entry: {
        app: ["./resources/js/app.js"]
    },
    output: {
        path: currentDir + "/public/build",
        filename: "[name].bundle.js"
    },
    module: {
        rules: [
            {
                test: /\.css$/,
                oneOf: [
                    {
                        resourceQuery: /^\?raw$/,
                        use: ["style-loader", "css-loader"]
                    },
                    {
                        loaders: [
                            "style-loader",
                            {
                                loader: "css-loader",
                                options: { modules: true, importLoaders: 2 }
                            },
                            postcssLoader,
                            sassLoader
                        ]
                    }
                ]
            },
            {
                test: /\.less$/,
                loaders: [
                    "style-loader",
                    "css-loader",
                    postcssLoader,
                    "less-loader"
                ]
            },
            {
                test: /\.scss$/,
                loaders: [
                    "style-loader",
                    "css-loader",
                    postcssLoader,
                    sassLoader
                ]
            },
            {
                test: /\.(jpg|png|gif|svg)$/,
                loaders: {
                    loader: "url-loader",
                    options: {
                        limit: 5000,
                        name: "[name]-[hash].[ext]"
                    }
                }
            },
            {
                test: /\.(ttf|eot|woff|woff2|mp3)$/,
                loaders: ["file-loader"]
            },
            {
                test: /\.js$/,
                exclude: /node_modules/,
                use: {
                    loader: "babel-loader",
                    options: {
                        cacheDirectory: true,
                        babelrc: false,
                        presets: [
                            require.resolve(
                                "@colbycommunications/babel-preset-colby"
                            )
                        ]
                    }
                }
            }
        ]
    },
    plugins: [
        // Clean build folder
        new CleanWebpackPlugin(),

        // Show notifications
        new WebpackNotifierPlugin()
    ],
    resolve: {
        modules: [
            "node_modules",
            path.resolve("./"),
            path.resolve("./resources/assets"),
            path.resolve("./node_modules")
        ],
        alias: {
            // Use this libraries always from this location
            react: path.resolve("./node_modules/react"),
            "react-dom": path.resolve("./node_modules/react-dom")
        },
        mainFields: ["browser", "main", "module"],
        extensions: [".js", ".json"]
    },

    optimization: {
        noEmitOnErrors: true
    }
};

if (process.env.NODE_ENV === "production") {
    config = {
        mode: "production",
        entry: {
            app: ["./resources/js/app.js"]
        },
        output: {
            path: currentDir + "/public/build",
            filename: "[name].bundle.js"
        },
        module: {
            rules: [
                {
                    test: /\.js$/,
                    exclude: /node_modules/,
                    use: [
                        {
                            loader: "babel-loader",
                            options: {
                                cacheDirectory: true,
                                babelrc: false,
                                presets: [
                                    require.resolve(
                                        "@colbycommunications/babel-preset-colby"
                                    )
                                ]
                            }
                        }
                    ]
                },
                {
                    test: /\.scss$/,
                    use: [
                        MiniCssExtractPlugin.loader,
                        { loader: "css-loader", options: { minimize: true } },
                        postcssLoader,
                        sassLoader
                    ]
                },
                {
                    test: /\.css$/,
                    oneOf: [
                        {
                            resourceQuery: /^\?raw$/,
                            use: ["style-loader", "css-loader"]
                        },
                        {
                            loaders: [
                                MiniCssExtractPlugin.loader,
                                {
                                    loader: "css-loader",
                                    options: {
                                        modules: true,
                                        importLoaders: 2,
                                        minimize: true
                                    }
                                },
                                postcssLoader,
                                sassLoader
                            ]
                        }
                    ]
                },
                {
                    test: /\.(png|svg|jpg|gif)$/,
                    use: ["file-loader"]
                }
            ]
        },
        plugins: [
            // Clean build folder
            new CleanWebpackPlugin(),
            new MiniCssExtractPlugin({
                filename: "app.bundle.css"
            })
        ],
        resolve: {
            modules: [
                "node_modules",
                path.resolve("./"),
                path.resolve("./node_modules")
            ],
            mainFields: ["browser", "main", "module"],
            extensions: [".js", ".json"]
        },
        optimization: {
            noEmitOnErrors: true,
            minimizer: [
                new TerserPlugin({
                    parallel: true,
                    terserOptions: {
                        ecma: 6
                    }
                }),
                new OptimizeCSSAssetsPlugin({})
            ]
        }
    };
}

mix.webpackConfig(config);
```

### Dist Folder
In our plugins, themes, packages, we want to build bundle files or other assets into a `dist` directory.

### Notes
#### CSS Modules
If you want to load `css-modules` and global css files simultaneously, the best way is to use in `webpack.config.js`:
```
{
    test: /\.css$/,
    oneOf: [
        {
            resourceQuery: /^\?raw$/,
            use: ["style-loader", "css-loader"]
        },
        {
            loaders: [
                MiniCssExtractPlugin.loader,
                {
                    loader: "css-loader",
                    options: {
                        modules: true,
                        importLoaders: 2,
                        minimize: true
                    }
                },
                postcssLoader,
                sassLoader
            ]
        }
    ]
},
```
where `resourceQuery: /^\?raw$/` will load global stylesheets from dependencies as raw CSS. For example, when you import stylesheets from dependencies, you should format them like this: `import "froala-editor/css/froala_style.min.css?raw"`\
This way, webpack will know to read the file as raw CSS instead of trying to do a bunch of css-module things.