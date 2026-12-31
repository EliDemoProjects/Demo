# SCA File Analysis

These APIs enable you to upload a supported type of report file for SCA analysis, and retrieve results. The results include detailed info about the packages specified in the file as well as all associated vulnerabilities, supply chain risks and license info.

> This service currently supports SBOMs in CycloneDx (v1.0-1.6) and SPDX (v2.2) formats. It is mandatory to include the Package URL (purl) for each package in the SBOM. For more information about purl syntax, see [here](https://spdx.github.io/spdx-spec/v3.0/model/Software/Properties/packageUrl/).

{% hint style="danger" %}
This API does not run a full SCA scan of your project. To run a full SCA scan, use the `/scans/` endpoint.
{% endhint %}
