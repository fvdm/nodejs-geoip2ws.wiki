Development
-----------

The source code repository has two main branches: `master` and `develop`.
The `master` is exactly the same as the latest release on [npm](https://www.npmjs.com/package/geoip2ws),
while `develop` is where all development happens and other branches and Pull Requests are merged into.

When you intent to submit a Pull Request, please code against the `develop` branch.


[![Travis CI](https://travis-ci.org/fvdm/nodejs-geoip2ws.svg?branch=develop)](https://travis-ci.org/fvdm/nodejs-geoip2ws)

[![Codeship](https://codeship.com/projects/199d3700-7bc9-0133-302f-5e23d6b78f76/status?branch=master)](https://codeship.com/projects/119704)

* [Source code](https://github.com/fvdm/nodejs-geoip2ws)
* [Contribution Guide](https://guides.github.com/activities/contributing-to-open-source/#contributing)


### Testing

You can test your code with `npm test` in the source path or simply create a PR and see what happens.

* With account the API endpoint is at `https://geoip.maxmind.com`: credits count, real data.
* Without account the API endpoint is at `https://frankl.in`: no credits, no logs, fake data.


#### Test configuration

variable          | description                   | default
------------------|-------------------------------|----------------------------------------
GEOIP2WS_USERID   | Account user ID               | *null*
GEOIP2WS_LICENCE  | Account license key           | *null*
GEOIP2WS_SERVICE  | `country`, `city`, `insights` | city
GEOIP2WS_TIMEOUT  | Wait time out in ms           | 5000
GEOIP2WS_ENDPOINT | API endpoint, i.e. http proxy | `https://geoip.maxmind.com/geoip/v2.1/`


Example: `GEOIP2WS_TIMEOUT=30000 npm test`
