#### Regression scenario

The application based on configuration creates a pool of browser instances where execute input test cases. When a single test ends the result is collected and prepared to be written into final document when all tests are executed or when timeout occurs (30 minutes).

#### Local browser

This is the simplest working scenario for application. It launches up to five local Firefox browser instance and spreads all input test cases over them.

```
e.g.
java -jar regression-fe-scala-assembly-0.1.0.jar --testfile SampleTestBook.xlsx --sheetname CustomerSheet
```

#### Remote browser

To lighten machine where application is executed, it's possible to demands to [Selenium Grid](http://www.seleniumhq.org/docs/07_selenium_grid.jsp#starting-selenium-grid) browser pool handling. The final report is always generated locally.

```
e.g.
java -jar regression-fe-scala-assembly-0.1.0.jar --testfile SampleTestBook.xlsx --sheetname CustomerSheet --grid "http://192.168.1.5:4444/wd/hub"
```

#### Logging execution

Generally the application log can be skipped (or demanded to developing activity like trouble shooting) but there are situation where a log detail can improve understanding of generated report. The logging library is *logback* and to enable logging is necessary to pass a logback compatible configuration.

```
e.g.
java -jar regression-fe-scala-assembly-0.1.0.jar --testfile SampleTestBook.xlsx --sheetname CustomerSheet --logfile logbackConf.xml
```