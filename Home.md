This is the _wiki_ for the **Content Gateway** monorepo. You can follow the links below to learn more.

-   [Content Gateway API][cg-api-project]: central storage module for both *schema*s and _data_.
-   [Content Gateway Loader][cg-loader-project]: module responsible for implementing the _pull_ ingeration mechanism (eg: when we load data from external systems)
-   [Content Gateway SDK][cg-sdk-project]: library package responsible for implementing the _push_ integration mechanism (eg: when you send the data to the CG API).

If you want to write custom _pull_ integration logic, head over to the [Content Gateway Loader][cg-loader-project] `README` and read the guide.

If you want to consume content from the Content Gateway API, take a look at our [GraphQL API][graphql-api].

If you want to start working on the Content Gateway read on.


### Creating a Loader

If you've read all this you might want to get your toes wet by creating a loader! Fret not, we've got you covered. Take a look at the guide in the [Loader's README file][cg-loader-project].

[cg-sdk-project]: /libs/banklessdao/content-gateway-sdk
[cg-api-project]: /apps/content-gateway-api
[cg-loader-project]: /apps/content-gateway-loader
[graphql-api]: https://prod-content-gateway-api.herokuapp.com/api/v1/graphql
