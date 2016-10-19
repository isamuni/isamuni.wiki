## General info

- Deploying using docker
- Scalability is not an issue for the moment (October 2016)

## Rails

- Run it using **thin** (rather than webrick)

## Benchmarking

Interesting tools are:
- ab - apache benchmark

## nginx

- Rate limiting: https://lincolnloop.com/blog/rate-limiting-nginx/
- Auth: https://www.digitalocean.com/community/tutorials/how-to-set-up-password-authentication-with-nginx-on-ubuntu-14-04
  - We may want to restrict the access to the platform for alpha testing
- Can act as load balancer too