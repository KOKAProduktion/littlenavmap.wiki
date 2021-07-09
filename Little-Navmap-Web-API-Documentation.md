# Structure

- src

    - web
        - **WebController**: _Instantiating and holding the WebApiController_
        - **RequestHandler**: _Passing API requests to the WebApiController_
    - webapi
        - **WebApiController**: _Resolving requests to dynamically invoked child classes of AbstractActionsController_
        - **ActionsControllerIndex**: _Available action controller classes registry_
        - **AbstractActionsController**: _Base class for invokable action controllers_
            - **AbstractLnmActionsController**: _Base class for LNM-specific action controllers_
                - **AirportActionsController**: _Airport actions controller implementation_
        - **WebApiRequest**: _Generic request object_
        - **WebApiResponse**: _Generic response object_
    - common
        - **AbstractInfoBuilder**: _Generic interface for LNM-specific views_
            - **JsonInfoBuilder**: _JSON info builder implementation, using [nlohmann/json](https://github.com/nlohmann/json) library via atools_
        - **InfoBuilderTypes**: _Generic info builder parameter structs_
    - web
        - webapi.yaml: [OpenApi](https://swagger.io/specification/) specification of the Little Navmap Web API

# Concepts

## Request Resolution

```
URL-Pattern: /<apibasepath>/<controller>/<action>
```
Example
```
/api/airport/info?ident=eddm
RequestHandler - /api -> WebApiController - /airport/info -> dynamically invokes matching AirportActionsController::infoAction
```
## MVC

- The LNM model is being exposed to action controllers via their **AbstractLnmActionsController** parent class
- The requested actions controller is resolving the requests params, querying the data from the model and passing it to the view/info builder via the **AbstractInfoBuilder** interface using defined **InfoBuilderTypes** as data transfer objects
- The view/info builder is mapping and formatting the provided data and returning the response body value

## Info Builders / Views