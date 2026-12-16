# Contributions and source mapping

The upstream CVAT history comes from the pinned public revision. The Deeptrain source import contains both upstream files and local changes. Import credit identifies the recorded contributor who brought the local changes into the source repository. It does not establish authorship of every imported line.

| Deeptrain source | Contributor credit | Release contribution |
| --- | --- | --- |
| `bf73ca1` | L. Schmidt | Patch 0001 carries the two tagging components and registration form delta. Patch 0008 carries the CPU/GPU model functions with operator-supplied weights. Compose carries the shared mount and optional Nuclio socket. |
| `0029bc7`, `3e84ad4`, `6d80753`, `822b8aa`, `05883d3`, `3837806`, `007d488`, `00da47c` | L. Schmidt | Deployment and administration documentation adapted into the release README. |
| `8b5b6f7` | L. Schmidt | Patch 0003 adds the export utility. The example comparison output is omitted. |
| `6e53441`, `5824e6b` | L. Schmidt | Annotation-export data omitted. |
| `9fa78c1` | Youssef Kashef | Patch 0004 extracts export utilities. |
| `fc9018f` | Youssef Kashef | Patch 0005 adds the CLI and ZIP input support. |
| `68b25cd` | Youssef Kashef | Patch 0006 adds batch processing. |
| `57e7013` | Youssef Kashef | Deployment documentation adapted into the release README. |
| `6bc8e26` | Youssef Kashef | Patch 0007 preserves the optional batch frame count and its default. |

Author names and dates are carried in the patches. The release uses non-deliverable attribution addresses. Patches 0002 and 0009 and the portable packaging are new work.
