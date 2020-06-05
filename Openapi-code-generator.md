## Usage ##
To use the command directly in the terminal, please install our package globally or execute the command with following line: `$(npm bin)/generate-api generate --help`

Alternatively, they can define the script in package.json:
```
"generate:api" : "generate-api -i swaggerUrl -g typescript-axios"
```
and execute `npm run generate:api` to generate code.

## Options available ##
Generally, the options available are similar to existing [openapi-generator tools](https://openapi-generator.tech/docs/usage ). You can browse the [page](https://openapi-generator.tech/docs/generators#documentation-generators) for extra options for each generator.

```
// Example of usage of extra options for typescript-axios generator
generate-api -i swagger/url -g typescript-axios -p withSeparateModelsAndApi=false,withInterfaces=true
```

### Customs options for `generate` command in our library ###
| Option                      | Description                                                    | Example of usage                                     |
| ------------------------------| ---------------------------------------------------------------| -----------------------------------------------------------|
| openapiTemplate                 | generate code with openapi default templates<sup>[1](#optionFootnote1)</sup>                | `generate-api -i swagger/url -g typescript-axios --openapiTemplate` |
| disableDirClean                 | disable removing of output folder when generating code       | `generate-api -i swagger/url -g typescript-axios --disableDirClean` |
| disableMock                     | disable mock from generating when generating code            | `generate-api -i swagger/url -g typescript-axios --disableMock` |
| baseUrl<sup>[2](#optionFootnote2)</sup>         | base url of SEB default templates                              | `generate-api -i swagger/url -g typescript-axios --baseUrl https://baseurl` |
| interceptorPath<sup>[3](#optionFootnote3)</sup> | insert custom interceptor in code generated with `sebTemplate` | `generate-api generate -i swagger/url --interceptorPath @customPath/interceptor` |
| configPath<sup>[4](#optionFootnote4)</sup>      | insert custom config in code generated with `sebTemplate`      | `generate-api -i swagger/url -g typescript-axios --configPath CustomConfigPath` |

#### Footnotes ####
<a name="optionFootnote1">Note 1</a>: If not specified, SEB template will be used by default. For SEB templates, currently only support for `typescript-axios` generator

<a name="optionFootnote2">Note 2</a>: if baseUrl is not passed, the default URL with being the base URL of swagger URL, if the URL is not valid, http://localhost will be the baseUrl

<a name="optionFootnote3">Note 3</a>: interceptorName and interceptorPath must be called together, in order to use custom interceptor, please use or extend interface `AxiosResponseInterceptor`

<a name="optionFootnote4">Note 4</a>: configName and configPath must be called together, in order to use custom config, please use or extend interface `DefaultConfig`

### Side notes ###
User can define their own templates as well, by specifying `templates directory` with option `-t`. The files' name of the templates directory must be corresponding to the default file name in [openapi generator](https://github.com/OpenAPITools/openapi-generator/tree/master/modules/openapi-generator/src/main/resources).

