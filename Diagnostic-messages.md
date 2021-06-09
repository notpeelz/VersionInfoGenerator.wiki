## VIG0001

**Message**: VersionInfoGenerator was run without the necessary MSBuild properties.

**Possible causes**:

- `build` assets were excluded from being consumed.

- A dependency is causing VersionInfoGenerator to flow to your project, most likely because they don't have `PrivateAssets="all"` on their `<PackageReference Include="VersionInfoGenerator">` tag.