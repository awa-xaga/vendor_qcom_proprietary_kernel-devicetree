# SPDX-License-Identifier: GPL-2.0

# Keep the standalone 5.15 external-tree build scoped to OnePlus 6/6T artifacts.
dtb-y += sdm845-oneplus-enchilada.dtb
dtb-y += sdm845-oneplus-enchilada-overlay.dtbo
dtb-y += sdm845-oneplus-fajita.dtb
dtb-y += sdm845-oneplus-fajita-overlay.dtbo

# The standalone base carries the PVT board identity; symbols remain available
# for offline DTBO compatibility checks.
DTC_FLAGS_sdm845-oneplus-enchilada += -@
DTC_FLAGS_sdm845-oneplus-enchilada-overlay += -@
DTC_FLAGS_sdm845-oneplus-fajita += -@
DTC_FLAGS_sdm845-oneplus-fajita-overlay += -@

always := $(dtb-y)
clean-files := *.dtb *.dtbo
