https://grafana.com/products/cloud/

* Grafana Cloud,
  * == 👀cloud-hosted observability platform👀
    * FULLY managed by Grafana Labs
  * enable observability /
    * freely customized
    * support MULTIPLE data sources & integrations /
      * 👀enable to correlate metrics + logs + traces👀
        * _Example:_ infrastructure + applications + business + security
    * templated dashboards
    * if massive scale -> cost efficiency
      * _Example:_
        * 1M TBS / 1@ year
        * 100M TBS / 3 year
  * vs ownership
    * reduce total cost
  * IA features
  * built-in secure connections -- to -- data sources
    * SSO
    * SAML
    * LDAP
    * RBAC

# Features
https://grafana.com/products/cloud/features/

## Cloud integrations

* Grafana Cloud
  * provides
    * pre-built integrations
      * Infrastructure components: MySQL, Postgres, Redis, Memcache
    * prebuilt dashboards & alerts

## Cloud dashboards (Grafana)

* Grafana
  * == center of EVERY Grafana Cloud stack
  * allows you to,
    * about metrics,
      * query,
      * visualize,
      * alert on,
      * understand
    * about dashboards
      * Create, 
      * explore,
      * share

## Cloud metrics
* Prometheus 
  * == 👀standard -- for -- cloud native monitoring👀
    * vertical scale
  * challenges
    * ACROSS regions
    * horizontal sharding
      * how to split data | MULTIPLE Prometheus servers? 

* **Grafana Cloud**
  * vs manual Prometheus
    * easy & FULLY manage scale
    * ❌NOT only metrics❌
      * metrics + logs + trace + ...

## Cloud logs

* cloud native & microservice-based architectures
  * cons
    * MANY logs

* Grafana Loki
  * == log aggregation project /
    * Prometheus-inspired 
      * Reason:🧠use the Prometheus' service discovery🧠
      * -> 
        * 👀log's labels == metric's labels👀
        * easily switch BETWEEN metrics & logs
        * Loki's LogQL == Prometheus' PromQL

## Cloud traces
* microservices architecture pattern
  * increase complexity
    * _Examples:_
      * MANY microservices / 1! request
      * attribute latency spikes & errors / service
  * require
    * distributed tracing

* distributed tracing
  * == technique
    * allows
      * diagnose
        * latency
        * errors

* Grafana Tempo
  * | Grafana Cloud,
    * pros 
      * easy-to-use,
      * highly scalable,
      * cost-effective distributed tracing system
      * switch BETWEEN metrics + logs + traces 
  * allows
    * sampling

* sampling
  * == technique /
    * ONLY record traces / subset of your requests
 
* compatible with
  * OpenTelemetry
  * Zipkin
  * Jagger

## Cloud alerting
* Prometheus and Alertmanager offer some of the most powerful alerting capabilities available
* A single, consistent alerting rule can generate multiple notifications, powered by Prometheus’s multi-dimensional, label-based data model
* Alertmanager can use these labels to route notifications for the same alert rule to different teams
* Alertmanager can also group and deduplicate notifications together into a single email to reduce interruptions
* With the open source tools, all of this power is controlled by a set of YAML-based configuration files, loaded on the same machine as Prometheus and Alertmanager
* But often the team that wants to build alerting rules is different from the team that manages the Prometheus servers.
* With Grafana Cloud alerting, a simple UI embedded right in your Grafana instance can be used to manage alerts — allowing your alerting to become self-service
* Create, manage, and silence all of your alerts within one simple Grafana Cloud alerting page
* All these options are also available via a RESTful API with tooling to enable a GitOps-style workflow.

Grafana Cloud also allows Prometheus-style alerting on the contents of the logs
* A unified experience allows you to manage alerting rules for both metrics and logs directly in Grafana
* This is especially useful for third-party systems that don’t export metrics.
