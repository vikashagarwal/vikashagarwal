## Hi, I'm Vikash 👋

**Ruby on Rails Tech Lead · Full-Stack Engineer** · Pune, India

I've spent 11+ years building and scaling multi-tenant B2B SaaS products end to end. I lead an engineering team and stay hands-on: architecture, API and system design, and code quality across Rails and modern JavaScript/TypeScript front-ends.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-vikash--agarwal-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vikash-agarwal)
[![Email](https://img.shields.io/badge/Email-agarwalvikash209%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:agarwalvikash209@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-2E7D32?style=flat&logo=readthedocs&logoColor=white)](./Vikash_Agarwal_Resume.pdf)

### Open source

**[exposure_audit](https://github.com/vikashagarwal/exposure_audit)**, a Ruby gem I built and maintain

[![Gem Version](https://img.shields.io/gem/v/exposure_audit?style=flat&logo=rubygems&logoColor=white)](https://rubygems.org/gems/exposure_audit)
[![Downloads](https://img.shields.io/gem/dt/exposure_audit?style=flat)](https://rubygems.org/gems/exposure_audit)

Lists the open vulnerabilities a Rails app is exposed to, and says whether the app really uses the vulnerable code or only has the package installed. It also flags risky changes in a gem update before you install it, and runs in CI as a GitHub Action or Docker image. [See a live demo report](https://vikashagarwal.github.io/exposure_audit/demo/).

**Merged pull requests**

- **Rails** [#60774](https://github.com/rails/rails/pull/60774): fix a memory leak where every `render inline:` left behind a method name (a Symbol) that Ruby never frees.
- **Rails** [#60765](https://github.com/rails/rails/pull/60765): raise at boot on an invalid `config.action_dispatch.show_exceptions`, instead of silently treating it as `:all`.
- **Rails** [#60761](https://github.com/rails/rails/pull/60761): document how to replace the deprecated open redirect setting when upgrading to Rails 8.1.
- **RubyGems / Bundler** [#10264](https://github.com/ruby/rubygems/pull/10264): apply the cooldown for newly published versions to inline gemfiles and to plugins installed by `bundle update`.
- **CSV** [#458](https://github.com/ruby/csv/pull/458): generate CSV with non-ASCII separators such as `•` without an encoding error, which had broken `CSV::Table#to_csv` since 3.3.8.
- **redis-client** [#344](https://github.com/redis-rb/redis-client/pull/344): stop one dropped TLS connection from causing false timeout errors on healthy connections in the same thread, when using the hiredis driver.
- **pdf-reader** [#682](https://github.com/yob/pdf-reader/pull/682): read UTF-8 text from PDF 2.0 files correctly, so titles, outlines and form fields no longer come out garbled.
- **write_xlsx** [#136](https://github.com/cxn03651/write_xlsx/pull/136): make writing many links to a worksheet much faster: 20,000 URLs now take 0.13 seconds instead of 20.5.

[All my merged pull requests to public repos →](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Avikashagarwal&type=pullrequests)

### What I do

- **Rails upgrades.** Major-version upgrades of large Rails monoliths, planned and shipped without downtime.
- **Application security.** OWASP-based hardening, security review findings, tenant isolation, auth hardening and dependency/CVE tracking.
- **Product engineering.** Full features end to end, from API and data model to UI, search and reporting.
- **Integrations.** SSO with SAML, OAuth, LDAP and SCIM, plus REST APIs for web and mobile clients.
- **Leading teams.** Code review, mentoring, technical estimation and Agile delivery.

### Tech I use

![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat&logo=ruby&logoColor=white)
![Rails](https://img.shields.io/badge/Rails-D30001?style=flat&logo=rubyonrails&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![AngularJS](https://img.shields.io/badge/AngularJS-E23237?style=flat&logo=angular&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat&logo=elasticsearch&logoColor=white)
![Sidekiq](https://img.shields.io/badge/Sidekiq-B1003E?style=flat&logo=ruby&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![RSpec](https://img.shields.io/badge/RSpec-6DB33F?style=flat&logo=ruby&logoColor=white)

### Experience at a glance

- **Tech Lead, Ruby on Rails** (2021 – present): lead a team of engineers on a multi-tenant B2B SaaS collaboration platform; own architecture, code standards, security and performance.
- **Senior Software Engineer** (2019 – 2021): built single sign-on across a suite of internal apps and a contracts portal for a travel-tech SaaS operating in several countries.
- **Software Engineer** (2018 – 2019): built core product modules, third-party integrations and background jobs; led a Rails major-version upgrade and added multi-language support.
- **Software Engineer** (2014 – 2017): built US healthcare apps with REST APIs for Android and iOS, mobile data sync and automated reporting.
