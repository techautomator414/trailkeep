# SPDX-License-Identifier: Apache-2.0
# Copyright 2026 Charlie Genova and contributors
#
# The Nu Html Checker, the HTML validity gate (NuHtmlChecker); the project publishes only a latest tag.
# The one place this image is named: TestImages reads the FROM line, and Dependabot's docker ecosystem
# proposes updates to the tag and the digest (issue 235). Keep exactly one FROM, pinned by digest.
#
# Version when pinned: the Nu Html Checker 26.11.20 (git revision c2805af), as reported by the pinned image.
# The image labels no version and the project publishes only latest, so the digest is the pin; when
# Dependabot moves it, refresh this note (docker run --rm <image> java -jar /vnu.jar --version).
FROM ghcr.io/validator/validator:latest@sha256:d97d70b2f58b8468c6fbc6a6fdf5c3bd594647aa6cc5acadca608b90f62a943f
