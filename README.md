# jmeterloadtest

A sample JMeter load test driven by Maven. The target host, number of users and timings are parameters, and each run generates the JMeter HTML dashboard. The demo site it was originally written for (newtours.demoaut.com) is offline, so treat this as an example to point at your own site: it will not pass until you do.

Only load test systems you own or have permission to test.

## Prerequisites

- A JDK (verified with JDK 25)
- Maven 3.9 or later (verified with 3.9.16)

JMeter itself is downloaded by Maven.

## Quick start

```bash
mvn clean verify -DAPP_URL=your-site.example -DUSERS=5 -DDURATION=60 -DRAMPUP_PERIOD=10 -DSTARTUP_DELAY=0
```

## Parameters

| Parameter | Meaning | Default |
|---|---|---|
| `APP_URL` | Host name of the site under test, without `http://`, port or path | `your-site.example` (placeholder) |
| `USERS` | Number of concurrent users (threads) | `1` |
| `DURATION` | How long the test runs, in seconds | `10` |
| `RAMPUP_PERIOD` | Seconds over which the users are started | `0` |
| `STARTUP_DELAY` | Seconds to wait before the test starts | `0` |

## How the test plan works

The plan is [src/test/jmeter/MercuryTour.jmx](src/test/jmeter/MercuryTour.jmx). Its one thread group repeats this flow until `DURATION` ends, with a random 2 to 3 second pause before each request:

- Reads a `name` and `email` from [testdata.csv](src/test/jmeter/testdata.csv), starting again at the top when the rows run out.
- `submitRegistrationForm` POSTs the registration form to `mercurycreate_account.php`.
- A response assertion on that request expects the page to contain `Dear <name>`.
- `getSuccessPage` GETs `create_account_success.php`.

## Results

| Output | Location |
|---|---|
| Raw results (CSV) | `target/jmeter/results/MercuryTour.csv` |
| HTML dashboard | `target/jmeter/reports/MercuryTour/index.html` |
| JMeter log | `target/jmeter/logs/` |

## Adapting it to your site

Open `src/test/jmeter/MercuryTour.jmx` in the JMeter GUI (5.6.3) and change:

- **HTTP Request Defaults**: protocol (`http`) and port, if your site needs something else.
- **submitRegistrationForm**: path and form fields. The password comes from the `EXAMPLE_PASSWORD` variable on the test plan; the phone number and country are example values.
- **getSuccessPage**: path.
- **HTTP Header Manager** under each request: `Origin` and `Referer` (both assume `http`).
- **Response Assertion**: the text your page returns on success.

Put your own rows in `testdata.csv`, keeping the `name,email` header. If you change the columns, update the variable names in the **Test_Data** element too. If you change a default, change it in both `pom.xml` and the test plan.

## Pass/fail behaviour

A failed request or assertion does not stop the test. When it finishes, the build fails if more than 1% of samples failed. To change the limit, set `ERROR_RATE_THRESHOLD` (a percentage):

```bash
mvn clean verify -DAPP_URL=your-site.example -DERROR_RATE_THRESHOLD=5
```

The threshold covers errors only, not response times or throughput.
