# Archived Box/rclone workflow

This page documents an older Box-based data workflow. **It is not part of current lab setup.** Active shared research data are on [PARCC Betty's VAST storage](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code#paths-to-data-artifacts); follow [Synchronizing Data and Code](https://github.com/Katsevich-Lab/lab-resources/wiki/Synchronizing-Data-and-Code) for current transfer guidance.

Historically, some import scripts used `rclone copy` to upload data to a Box remote. Do not add a Box upload to a new import script by default, and do not treat an old `Box:data/...` path as the authoritative location of lab data. If a legacy dataset still requires Box access, arrange that specific access with Gene. Keep any `rclone.conf` containing credentials private.
