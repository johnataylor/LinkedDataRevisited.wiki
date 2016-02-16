We implement stateless services that do the actual work like applying transformations. But the actual metadata that drives the behavior is held in a gist.

From the runtime's point of view the gist is acting as a read-only store.

The gist is very easy to use but actually makes for a surprisingly sophisticated metadata store. For example, in github it is protected with 2-factor auth, it is web accessible, and it has built in version control.

Because the service is stateless it is easy to scale out. If the work of running the transformations becomes too much for a single machine we can easily add more.