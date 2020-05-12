## Usage ##
To use the command directly in the terminal, please install our package globally or execute the command with following line: `$(npm bin)/generate-api generate --help`

Alternatively, they can define the script in package.json:
```
"generate:api" : "generate-api generate ..."
```
and execute `npm run generate:api` to generate code.

## Options available ##
Generally, the options available are similar to existing [openapi-generator tools](https://openapi-generator.tech/docs/usage ). You can browse the [page](https://openapi-generator.tech/docs/generators#documentation-generators) for extra options for each generator.

```
// Example of usage of extra options for typescript-axios generator
generate-api generate -i swagger/url -p withSeparateModelsAndApi=true,withInterfaces=true
```

### Customs options for `generate` command in our library ###
| Option                      | Description                                                    | Example of usage                                     |
| ------------------------------| ---------------------------------------------------------------| -----------------------------------------------------------|
| sebTemplate                 | generate code with SEB default templates <sup>[1](#optionFootnote1)</sup>          | `generate-api generate -i swagger/url --sebTemplate` |
| baseUrl<sup>[2](#optionFootnote2)</sup>         | base url of SEB default templates                              | `generate-api generate -i swagger/url --baseUrl https://baseurl --sebTemplate` |
| interceptorName<sup>[3](#optionFootnote3)</sup> | insert custom interceptor in code generated with `sebTemplate` | `generate-api generate -i swagger/url --interceptorName CustomInterceptorName --interceptorPath @customPath/interceptor --sebTemplate` |
| interceptorPath<sup>[3](#optionFootnote3)</sup> | insert custom interceptor in code generated with `sebTemplate` | `generate-api generate -i swagger/url --interceptorName CustomInterceptorName --interceptorPath @customPath/interceptor --sebTemplate` |
| configName<sup>[4](#optionFootnote4)</sup>      | insert custom config in code generated with `sebTemplate`      | `generate-api generate -i swagger/url --interceptorName CustomInterceptorName --interceptorPath @customPath/interceptor --configName CustomConfig --configPath CustomConfigPath --sebTemplate` |
| configPath<sup>[4](#optionFootnote4)</sup>      | insert custom config in code generated with `sebTemplate`      | `generate-api generate -i swagger/url --interceptorName CustomInterceptorName --interceptorPath @customPath/interceptor --configName CustomConfig --configPath CustomConfigPath --sebTemplate` |

#### Footnotes ####
<a name="optionFootnote1">Note 1</a>: currently only support for `typescript-axios` generator

<a name="optionFootnote2">Note 2</a>: if baseUrl is not passed, the default URL with being the base URL of swagger URL, if the URL is not valid, http://localhost will be the baseUrl

<a name="optionFootnote3">Note 3</a>: interceptorName and interceptorPath must be called together, in order to use custom interceptor, please use or extend interface `AxiosResponseInterceptor`

<a name="optionFootnote4">Note 4</a>: configName and configPath must be called together, in order to use custom config, please use or extend interface `DefaultConfig`

### Side notes ###
User can define their own templates as well, by specifying `templates directory` with option `-t`. The files' name of the templates directory must be corresponding to the default file name in [openapi generator](https://github.com/OpenAPITools/openapi-generator/tree/master/modules/openapi-generator/src/main/resources).

