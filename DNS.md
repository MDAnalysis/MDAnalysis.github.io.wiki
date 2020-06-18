We have our own domain **mdanalysis.org** (registered with [GoDaddy](https://sso.godaddy.com); [@orbeckst](https://github.com/orbeckst) is responsible for paying and administrating the domain). We set up [a custom domain with GitHub pages](https://help.github.com/articles/setting-up-a-custom-domain-with-github-pages/) so that our website is hosted as GH pages but appears under our domain, specifically as https://www.mdanalysis.org and https://mdanalysis.org. We use [CloudFlare](https://www.cloudflare.com/) to secure the website and to improve performance ([@orbeckst](https://github.com/orbeckst) registered the account).

## Security on CloudFlare
The *nameservers* are under [Cloudflare](https://www.cloudflare.com/)'s control (since 2017-09-28) so that we get a free SSL certificate and can have website and docs appear under SSL, i.e., https://mdanalysis.org (following the instructions from [@gsempe](https://github.com/gsempe): [Build a fast, secured and free static site in less than 3 hours](https://fillmem.com/post/fast-secured-and-free-static-site/)). [DNSSEC](https://support.cloudflare.com/hc/en-us/articles/209641907-How-does-DNSSEC-work-) was also enabled (by following the Cloudflare instructions for [How to add a DS record to GoDaddy](https://support.cloudflare.com/hc/en-us/articles/213586148)).


There are other implications due to using CloudFlare: CloudFlare acts as reverse proxy and *all* traffic to our sites is routed through their network (which likely screws up analytics unless one [restores original visitor IPs](https://support.cloudflare.com/hc/en-us/sections/200805497-Restoring-Visitor-IPs)). It provides caching and even static cache pages when the downstream resources are not accessible. It also provides some firewalling and protection against DDoS attacks (although this is not really our concern because we do not host any of our servers ourselves).  


## Repository urls

This has the additional effect that GH pages in repositories under MDAnalysis will also show up under our domain. Any tool that has its own repo (such as RotamerConvolveMD) can also have it's own docs such as http://www.mdanalysis.org/RotamerConvolveMD (one just has to craft the gh-pages branch carefully so that the index.html file appears at the top of the repo).

## Subdomains and subdirectories

MDAnalysis used to have its documentation at three URLs:

| URL                       | Repo name  | Description                               |
|---------------------------|------------|-------------------------------------------|
| mdanalysis.org/docs       | docs       | Docs for the latest release of MDAnalysis |
| mdanalysis.org/mdanalysis | mdanalysis | Docs for the dev version of MDAnalysis    |
| mdanalysis.org/UserGuide  | UserGuide  | User guide                                |

As of June 14 2020, however, we moved these subdirectories to subdomains. With doc versioning, the URLs should look like this:

| URL                               | Repo name  | Description                            |
|-----------------------------------|------------|----------------------------------------|
| docs.mdanalysis.org/$version      | mdanalysis | Docs for all versions of MDAnalysis    |
| userguide.mdanalysis.org/$version | UserGuide  | User guide                             |

GitHub's existing <organisation_name>/<repo_name> URL framework means that https://mdanalysis.org/mdanalysis redirects to https://docs.mdanalysis.org, and likewise for the user guide. However, the most sensible destination for https://docs.mdanalysis.org/ is to redirect to https://docs.mdanalysis.org/latest (i.e. the latest release). This poses a problem for the legacy urls of https://mdanalysis.org/docs and https://mdanalysis.org/mdanalysis; https://mdanalysis.org/docs no longer needs to exist if we implement versioned documentation, and https://mdanalysis.org/mdanalysis will redirect to the latest release docs via https://docs.mdanalysis.org/ .

We can use Cloudflare [Pagerules redirecting](https://blog.cloudflare.com/introducing-pagerules-url-forwarding/) to forward a specific subdirectory to a specific subdomain, and vice versa. For example, https://docs.mdanalysis.org used to forward to https://www.mdanalysis.org/docs. 

However, on the free plan we only have 3 free rules available. (+5 rules is $5/month!)


### Existing subdomain forwards


subdomain    | url |   target | target url | real host
------------------ | --- | --------- | ------------ | ----------
docs | https://docs.mdanalysis.org/documentation_pages/* | [dev docs](https://docs.mdanalysis.org/2.0.0-dev0/documentation_pages/*) | `https://docs.mdanalysis.org/2.0.0-dev0/documentation_pages` | GitHub (CloudFlare PageRule) (added June 2020 because Google is still returning old mdanalysis.org/mdanalysis links that don't redirect properly)
workshop | https://workshop.mdanalysis.org | [Workshop/Hackathon 2018](https://www.mdanalysis.org/WorkshopHackathon2018/) | `https://www.mdanalysis.org/WorkshopHackathon2018/` | GitHub (CloudFlare page rule)
www | https://www.mdanalysis.org | home page | `https://mdanalysis.github.io` | GitHub (CNAME)
``    | https://mdanalysis.org | home page | `https://mdanalysis.github.io` | GitHub (CloudFlare page rule)

And of course, https://mdanalysis.org and https://www.mdanalysis.org are the MDAnalysis GitHub-Pages.

## Other ways to redirect

As mentioned above, it would be convenient for https://docs.mdanalysis.org to redirect to https://docs.mdanalysis.org/latest . We could do this with a PageRule; it is likely much cheaper to keep an index.html in the mdanalysis repo (gh-pages branch) that consists of:

```html
<!DOCTYPE html>
<meta charset="utf-8">
<title>Redirecting to https://docs.mdanalysis.org/latest
<meta http-equiv="refresh" content="0; URL=https://docs.mdanalysis.org/latest">
<link rel="canonical" href="https://docs.mdanalysis.org/latest">
```

We can apply this to other URLs as well; e.g. this main website can keep docs.html and mdanalysis.html stubs that perform similar redirects.
