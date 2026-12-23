## Fixes

- Fix transparent crew compartment hulls when merging or detaching craft in the editor. Restore native materials for detached branches and reapply window optics on attachment.
- Fix procedural fairings retaining their transparent preview shader after hover. Verified material restoration on 160 panels across Stock and Retooled, including Silver and Gold. [#14](https://github.com/rockmeowstar/KSP_ShineFix/issues/14)
- Restore SS Enterprise reflections and transparency with the legacy SOCKrepainted 1.2 texture atlas. Verified in the editor, after craft reload, and on the runway. [#11](https://github.com/rockmeowstar/KSP_ShineFix/issues/11)
- Skip unavailable shader properties during material change tracking.

Verified on KSP 1.12.5 and Retooled 1.13.0 stable. The editor texture variant and Undo/Redo regression also passed.
