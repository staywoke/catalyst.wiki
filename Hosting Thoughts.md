# Hosting thoughts

- Heroku
  - easy
  - straightforward
  - positions itself as all-inclusive, but actually requires a number of third-party services
  - ultimately fairly expensive!
- AWS
  - more complex
  - more flexible
  - actually all-inclusive (any thing we need currently can be wrapped under the AWS umbrella)
  - requires more work to admin/maintain
  - could save a lot of $$$

## Cost Comparison

### Heroku
  - Dynos cost $7/mo (for the "hobby" class) or $25/mo (for the "standard" class)
  - and we'll want at least 4 dynos (3+ web, 1+ worker) to make sure things are reliable and fast for users
  - plus any possible Database charges (we can probably get away with the free options for now)
  - plus the 3rd-party services:
    - SSL cert
    - Redis service
    - Outgoing email sending
    - Storage of uploaded files

### AWS

AWS offers the _possibility_ of better utilizing resources being paid for

  - Critically, there's the [Free Tier](https://aws.amazon.com/free/) for the 1st 12-months
  - we could run a 3+ node cluster of `t2.micro`-class EC2 instances, (each cost around $10/mo)
    - each instance can run multiple Docker containers (instances of the app process, equivalent to Heroku's "Dyno")
    - _The Free Tier would cover one instance for free_
  - the Load Balancer costs vary by usage, but start at ~$22/mo
    - with what I anticipate might be 'heavy' usage of this app, it might grow to ~$50/mo, for example
    - _Under the Free Tier, (and given my expectations of the traffic we'll be getting) this would fall entirely within the free limits_
  - DB is definitely not free (we could try running it within the EC2 instances, but that's not worth the savings)
    - IDK how small an instance we can get away with here. (We could start at the smallest and scale up as needed.)
    - A `t2.micro` instance would be $12.96/mo
    - _Under the Free Tier, 1 `t2.micro` instance is free_
  - Redis is also not free
    - Running it via AWS ElastiCache, a `t2.micro` instance would be $12.24/mo
    - _Under the Free Tier, 1 `t2.micro` instance is free_
  - S3 is used for storing uploaded files; basically costless
    - _Under the Free Tier, entirely free up to 5GB storage_
  - AWS includes email-sending service Simple Email Service
    - _Under the Free Tier, entirely free up to 62,000 outbound messages_
  - unconditionally free SSL certs (to be used by AWS services, not available for export to Heroku for example)
