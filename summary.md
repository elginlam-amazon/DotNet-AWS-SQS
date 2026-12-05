# .NET 10 Migration Summary

## Upgraded projects
- `src/consumer/consumer.csproj`
- `src/publisher/publishApi.csproj`

## Final build result
Both projects: **0 errors, 0 warnings**.

---

## Changes made

### src/consumer/consumer.csproj
- Downgraded `Microsoft.Extensions.Configuration.Json` and `Microsoft.Extensions.Hosting` from `11.0.0-preview.7.26381.103` to `10.0.15`.  
  Reason: the preview packages pulled in `System.Text.Json` 11.0.0-preview.7 which carried a known moderate vulnerability (NU1902 / GHSA-cpw3-h88j-9f6x). The 10.0.15 stable packages resolve to a clean `System.Text.Json` build.

### src/consumer/Services/ConsumerWorker.cs
- Changed `_queueUrl = config["AWS:UrlQueue"]` to `_queueUrl = config["AWS:UrlQueue"] ?? throw new InvalidOperationException("AWS:UrlQueue configuration is missing.")`.  
  Reason: `IConfiguration["key"]` returns `string?`; the null-coalescing throw removes CS8601/CS8618 nullable warnings and makes the app fail fast on missing configuration instead of silently passing `null` to SQS calls.

### src/publisher/publishApi.csproj
- Upgraded `Microsoft.AspNetCore.OpenApi` from `10.0.10` to `10.0.15`.  
  Reason: 10.0.15 requires `Microsoft.OpenApi [2.13.0, 3.0.0)`, moving away from the vulnerable 2.0.0 build.
- Added explicit `<PackageReference Include="Microsoft.OpenApi" Version="2.13.1" PrivateAssets="all" />`.  
  Reason: pins the transitive `Microsoft.OpenApi` to the latest clean 2.x patch, eliminating NU1903 (GHSA-v5pm-xwqc-g5wc high-severity advisory on 2.0.0).

### src/publisher/Services/SqsService.cs
- Changed `_queueUrl = config["AWS:UrlQueue"]` to `_queueUrl = config["AWS:UrlQueue"] ?? throw new InvalidOperationException("AWS:UrlQueue configuration is missing.")`.  
  Same rationale as `ConsumerWorker.cs`.

---

## Next steps

No unresolved items. Both projects target `net10.0` and produce clean builds.
