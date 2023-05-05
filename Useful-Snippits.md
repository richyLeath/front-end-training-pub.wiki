 ## destructuring the name part of a function parameter that's an object

You can destructure the name part of a parameter (when its an object). This means that if an object is passed to the function, you can name the properties of the object you care about as the parameters and can ignore the rest of the properties if you want.

In the example below, the parameter is an object (shown by the {  }) containing a single property, queryParams, which itself is an object. The parameter name has been destructured e.g. { queryParams } to pull out the queryParams property of the passed in object. 

```
  async ({ queryParams }: { queryParams: {
        paginationParams?: PaginationParams
        filter: VesselPositionFilter
      }}, { rejectWithValue }) => {

```