# ASP Plugin API

This repo is built for ASP Final. See the [design document](ASP_Proposal_20268501_OmerFarukUyar.pdf) for more about design.

## JDK

I used OpenJDK 21.0.12.1.

## Run

``` shell
./gradlew bootRun
```

on Windows:

``` shell
gradlew.bat bootRun
```

The server starts on <http://localhost:8080>. Run `reset.sql`, then open `api.http` and run requests in order.
