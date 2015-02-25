By default we use Singleton Spring beans as Jersey Rest Resources, this may be different than you are used to as by default Jersey 2.x uses a new instance of a Rest Resource per request.

All of the Jersey per request injection options are available to you, but should be used at the method level.

The Singleton bean should not maintain per request state.