# Prototype Phase

## System Requirements

- Python (>=3.5)
- pip3
- MySQL server

## Running the App

To run the app in DEBUG mode, activate your virtual environment and
then run the app using `python3 -m src`. This will run the app on
localhost:5000. _DO NOT PUT IN PRODUCTION USING THIS METHOD_.

## Python Virtual Environment

This project uses `virtualenv` to manage packages. There is a script that
will install `virtualenv` and all packages. Run this the first time you clone
the repo.

```bash
source init.sh
```

Afterward, if you deactivate your session or log out of bash, you can
reactivate your virtualenv using the following command.

```bash
source flask/bin/active
```

## Environment File

Running _init.sh_ also creates a [.env](https://pypi.org/project/python-dotenv/)
template file. You will need to adjust the variables for your setup.
_Remember to keep this at mode 600 for security._

## Database Schema

Currently, the data backend is implemented in MySQL. Configure your
MySQL accordingly.

Obtain the data for the project and place it in the _data/_ folder.
Create your schema with _create_and_load.sql_. This is still in flux
as we nail down the specifics of the data model. 

Future state will change before production. For example, it is likely
we will be using a graph database such as Neo4j.

## Deployment

At this point, production deployment is only in planning phase.

The first the production WSGI will likely be implemented with
[`mod_wsgi`](https://flask.palletsprojects.com/en/1.1.x/deploying/mod_wsgi/)
since I am most experienced with Apache web servers. This is not required for
the prototype phase, but will be a consideration as development progresses.

We are considering the advantages of deploying with Amazon AWS tools.
Many of these tools have the power to streamline production deployment and
simplify load balancing. More to come after prototype phase.

## References

Documentation and walkthroughs down below:

- [Flask Documentation](https://flask.palletsprojects.com/en/1.1.x/)
- [Flask `mod_wsgi` Documentation](https://flask.palletsprojects.com/en/1.1.x/deploying/mod_wsgi/)
- [`mod_wsgi` Github Site](https://github.com/GrahamDumpleton/mod_wsgi)
- [Flask-RESTful Documentation](https://flask-restful.readthedocs.io/en/latest/)
