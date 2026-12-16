# DeepTrain CVAT

DeepTrain is a research project on driver assistance for railways. We use cab video to study how to recognize signals, tracks, and other features along the route. Training computer vision models requires large-scale frame-level video annotations, which we create using the open-source Computer Vision Annotation Tool (CVAT).
This repository packages our custom extensions for CVAT 2.35.0. You can either deploy the patched instance directly or follow the step-by-step walkthrough to re-implement these changes on top of the upstream release.

[Set up CVAT](#set-up) to run the patched instance, or follow the [step-by-step re-implementation walkthrough](WALKTHROUGH.md) to build the changes by hand off of the CVAT 2.35.0 release.

## Set up

Use Linux with Git, Bash, GNU coreutils, `flock`, Docker with BuildKit, and Compose 2.24.4+. Allow disk space for the CVAT worker containers.

```sh
./prepare
test -e .env || cp .env.example .env
mkdir -p media
./cvat config --quiet
./cvat build cvat_ui
./cvat up -d --no-build
```

Once `curl -fsS http://localhost:8086/api/server/about` succeeds, create an account with `./cvat exec cvat_server python manage.py createsuperuser` and sign in at `http://localhost:8086`. The registration customization hides the submit button. Configure server-side registration policy separately for shared deployments.

For shared access, use a trusted HTTPS reverse proxy. Set `CVAT_HOST` to its DNS name and `CVAT_BASE_URL` to the HTTPS origin. Forward the original `Host` and `X-Forwarded-Proto: https` to Traefik, limit forwarded-header trust to the proxy, and keep the Compose listener private.

## Use the features

- **Shared videos.** Put videos in `media/` or set `CVAT_SHARE_DIR` to an existing readable directory on the Docker host. Choose **Connected file share** when creating a task. The containers mount the share read-only.
- **Multi-frame tags.** In the Standard workspace, open **Tag** (under extra controls on smaller screens), choose a label, and set **Number of frames**. The range starts at the current frame. Select a span of available frames within the job because the action can tag deleted or out-of-range frames. Keep **Skip frames** and **Forward frames** targets within the job to avoid a navigation error.
- **Exports.** Run the tools in `.runtime/cvat/output_customization/` with Python 3.10+ and `tqdm==4.67.1`. The CLI accepts Datumaro JSON or a ZIP containing `annotations/default.json` for `combine`. See `python run_customize_cvat_export.py --help` for `combine`, `compare`, and `merch`. The `compare` command prompts for its second input. Use `bash run_customize_cvat_export_combine_from_dir.sh /path/to/exports` for ZIP batches.

Stop with `./cvat stop` and resume with `./cvat up -d --no-build`. **`./cvat down --volumes` deletes the stack’s named data volumes.**

## Contributors

**L. Schmidt (TU Berlin)** contributed the initial CVAT import, multi-frame tagging, the original export utility, and deployment documentation. [Contribution record](CONTRIBUTIONS.md)

## Funding acknowledgment

DeepTrain · Förderkennzeichen 19S23005C (Technische Universität Berlin)

> Gefördert durch das Bundesministerium für Wirtschaft und Klimaschutz aufgrund eines Beschlusses des Deutschen Bundestages.
>
> Finanziert von der Europäischen Union – NextGenerationEU.
