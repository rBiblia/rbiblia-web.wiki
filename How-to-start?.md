This is simplified version of the tutorial describing how to setup project for development purpose.

Step by step:

- clone [rbiblia-web](https://github.com/rBiblia/rbiblia-web) repo to your local drive

- create and fill `src/config/app.php` file based on the `app.dist.php` file in the same location. Reach out to [Rafał](https://kontakt.toborek.info) in order to get predefined file which will allows you to work with external development database without need of creating your own - this will speedup development process, especially if you are interested in working with the front side of the project

- run Docker:

```bash
make start
```

- install Composer and Node dependencies and compile all assets:

```bash
make dev
```

That's it. Your version of the project is hosted at [localhost](http://localhost).
