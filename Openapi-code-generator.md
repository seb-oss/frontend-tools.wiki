In order to use the command in the terminal, the user can install our package globally or call the command like this

`node ./node_modules/@sebgroup/frontend-tools/bin/generate-api`
Alternatively, they can define the script in package.json

`"generate:api" : "generate-api generate ..."`
The options are similar to openapi-generator tools, but there are few custom options to generate the code using our own templates.

in order to use our templates, one can generate the API using the following commands:

SEB templates with default config and no interceptor:

`generate-api generate -i swagger/url --sebTemplate`
SEB templates with default config and self-declared interceptor. The user will need to use or extend the interface of AxiosResponseInterceptor and DefaultConfig to include self-declared interceptors and configs in the template.

`generate-api generate -i swagger/url --interceptorName CustomInterceptorName --interceptorPath @customPath/interceptor --sebTemplate`
seb templates with self declared config and self declared interceptor:

`generate-api generate -i swagger/url --interceptorName CustomInterceptorName --interceptorPath @customPath/interceptor --configName CustomConfig --configPath CustomConfigPath --sebTemplate`
SEB templates with custom baseUrl (the default URL with being the base URL of swagger URL, if the URL is not valid, http://localhost will be the baseUrl)

`generate-api generate -i swagger/url --baseUrl https:/custombaseUrl --sebTemplate`
Currently, sebTemplate is only supported for typescript-axios generator. If one does not like the template, they can always generate the code using their own templates by using the following command:

`generate-api generate -i swagger/url -t dir/templates`
The default output folder will generated, user can define their own output directory as well. To check the options for the command run:

`generate-api help generate`