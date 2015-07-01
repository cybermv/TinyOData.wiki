You can use the TinyOData parser in several ways - you choose which one is the best fit for your application.

1. The simplest approach is to call the `RegisterTinyOData` extension method on the `HttpConfiguration` instance
The method adds a global action filter which checks if an action has a `ODataQuery<>` parameter, and if it does, it parses the query and sets the parameter value:

        public void SetUpWebApi(IAppBuilder app)
        {
            HttpConfiguration configuration = new HttpConfiguration();
            configuration.RegisterTinyOData();
            app.UseWebApi(configuration);
        }

2. The other approach is to add the `ParseODataQuery` attribute on a controller or action. In this way you can avoid registering it globally if it doesn't suit you:

        [ParseODataQuery]
        public IHttpActionResult Get(ODataQuery<Fruit> query)
        {
            IQueryable<Fruit> fruits = AllTheFruits();

            IQueryable<Fruit> queriedFruits = query.ApplyTo(fruits);
            List<Fruit> queriedFruitsList = queriedFruits.ToList();

            return Ok(queriedFruitsList);
        }

3. The advanced approach is to use the extension method 'ParseODataQuery<>()' on the `HttpRequestMessage`. The method is typed to the queried entity. By using this approach you avoid `ActionFilterAttribute`-s and action parameters, which may not suit you if you need the parsed query on a specific place outside the action:

        public IHttpActionResult Get()
        {
            IQueryable<Fruit> fruits = AllTheFruits();

            ODataQuery<Fruit> query = this.Request.ParseODataQuery<Fruit>();

            IQueryable<Fruit> queriedFruits = query.ApplyTo(fruits);
            List<Fruit> queriedFruitsList = queriedFruits.ToList();

            return Ok(queriedFruitsList);
        }