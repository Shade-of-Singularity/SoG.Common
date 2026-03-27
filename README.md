# SoG.Common
Common tools for SoG assets.

## Namespaces
Root namespace is called `SOG` and not `SoG` by convention, because in some environments (such as Unity), UI components will add automatic spacing to camel-case words. In which case, `SOGLogger` will become `SOG Logger`, and `SoGLogger` will become `So G Logger`.

To avoid this visual mess, in code, SoG code should be annoted as `SOG`, unless it cannot be accessed via reflection, or is not exposed to any UI components (e.g. in comments is fine).