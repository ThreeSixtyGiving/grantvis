GrantVis (Insights)
========

[![Coverage Status](https://coveralls.io/repos/github/ThreeSixtyGiving/insights-ng/badge.svg)](https://coveralls.io/github/ThreeSixtyGiving/insights-ng)

GrantVis has no backend database of its own: the browser fetches aggregate
grant data directly from a GrantNav instance's `/api/aggregates` endpoint
(see `GRANTNAV_BASE_URL` below), and Flask serves the templates/static
assets around it.

## Installation

### Local

```
python3 -m venv .ve
source .ve/bin/activate
pip install --upgrade pip

pip install -r requirements.txt
pip install -r requirements_dev.txt # if developing

export FLASK_APP=insights.wsgi:app
export FLASK_ENV=development # if developing
export MAPBOX_ACCESS_TOKEN=<mapbox_access_token> # required for the choropleth map
export GRANTNAV_BASE_URL=<grantnav_instance_url> # optional, defaults to https://grantnav.threesixtygiving.org
export SECRET_KEY=<secret_key> # optional, a random key is generated if unset
```

Note: GrantNav's `/api/aggregates` endpoint only sends CORS headers for a
fixed allowlist of origins, so pointing `GRANTNAV_BASE_URL` at the prod
instance from `http://127.0.0.1:5000` will hit CORS errors in a normal
browser. Either run against a local GrantNav instance, or use a browser
instance with web security disabled for local testing against prod.

### Dokku

```
dokku apps:create insights-ng

dokku config:set insights-ng FLASK_APP=insights.wsgi:app
dokku config:set insights-ng MAPBOX_ACCESS_TOKEN=<mapbox_access_token>

# Storage for static files
dokku storage:ensure-directory insights_static
dokku storage:mount insights-ng /var/lib/dokku/data/storage/insights_static:/insights_static

# Recommeneded timeout for nginx
dokku nginx:set insights proxy-read-timeout 300s
dokku proxy:build-config insights-ng

```

## Update requirements

Use `pip-compile` provided by `pip-tools` package to process requirements .in files.

```
pip install pip-tools
pip-compile requirements.in 
pip-compile requirements_dev.in 
```

## Run

### Development server

```
export FLASK_APP=insights.wsgi:app
export FLASK_ENV=development
flask run
```

### Tests

```
pytest tests
```

### Test coverage

```
coverage run -m pytest ./tests
coverage report
```

### Linter

```
black insights/
```

## Design System

Insights' design system is located in [360-ds](https://github.com/ThreeSixtyGiving/360-ds). Any change in CSS needs to
be made in [Insights' folder](https://github.com/ThreeSixtyGiving/360-ds/tree/master/src/project-styles/insights) and
then compile.

```
cd 360-ds
npm run compile-sass -- --project 'insights' --path '../insights/static/css/'
```
