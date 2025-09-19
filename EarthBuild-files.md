The following files were created by the EarthBuild (Earthly) project to extend the moby/buildkit functionality. This list excludes vendor-specific files.

```console
$ git remote -v                                                 
moby    git@github.com:moby/buildkit.git (fetch)
moby    git@github.com:moby/buildkit.git (push)
origin  git@github.com:EarthBuild/buildkit.git (fetch)
origin  git@github.com:EarthBuild/buildkit.git (push)
upstream        git@github.com:earthly/buildkit.git (fetch)
upstream        git@github.com:earthly/buildkit.git (push)

$ git diff --name-status --diff-filter=A moby/master origin/main | grep -v vendor
A	Earthfile
A	api/services/control/generate.go
A	api/services/registry/generate.go
A	api/services/registry/registry.pb.go
A	api/services/registry/registry.proto
A	api/services/registry/server.go
A	api/types/generate.go
A	cache/compression.go
A	cache/contenthash/generate.go
A	cache/gcanalytics.go
A	client/client_earthly.go
A	client/client_unix.go
A	client/client_windows.go
A	client/registry.go
A	client/reserve.go
A	client/sessions.go
A	client/shutdown.go
A	cmd/buildkitd/constants_unix.go
A	cmd/buildkitd/constants_windows.go
A	cmd/buildkitd/timeout_interceptor.go
A	cmd/buildkitd/util_unsupported.go
A	executor/oci/hooks.go
A	executor/runcexecutor/monitor_stats.go
A	exporter/earthlyoutputs/export.go
A	exporter/earthlyoutputs/registry/eodriver/eodriver.go
A	exporter/earthlyoutputs/registry/eodriver/multimultiprovider.go
A	exporter/earthlyoutputs/registry/registry.go
A	frontend/gateway/pb/generate.go
A	session/auth/authprovider/podman.go
A	session/auth/generate.go
A	session/configurabletimeout.go
A	session/filesync/generate.go
A	session/localhost/generate.go
A	session/localhost/localhost.go
A	session/localhost/localhost.pb.go
A	session/localhost/localhost.proto
A	session/localhost/localhostprovider/localhostprovider.go
A	session/pullping/generate.go
A	session/pullping/pullping.go
A	session/pullping/pullping.pb.go
A	session/pullping/pullping.proto
A	session/secrets/generate.go
A	session/socketforward/copy.go
A	session/socketforward/generate.go
A	session/socketforward/socket.go
A	session/socketforward/socket.pb.go
A	session/socketforward/socket.proto
A	session/socketforward/socketprovider/socketprovider.go
A	session/sshforward/generate.go
A	session/upload/generate.go
A	snapshot/diffapply_freebsd.go
A	snapshot/diffapply_windows.go
A	solver/errdefs/generate.go
A	solver/inconsistent_graph_state_error_tracker.go
A	solver/llbsolver/provenance/buildconfig.go
A	solver/pb/generate.go
A	sourcepolicy/pb/generate.go
A	util/apicaps/pb/generate.go
A	util/appdefaults/appdefaults_all.go
A	util/archutil/Dockerfile
A	util/archutil/Makefile
A	util/imageutil/schema1.go
A	util/imageutil/schema1_test.go
A	util/progress/filtered.go
A	util/semutil/weighted.go
A	util/stack/generate.go
A	util/system/atime_unix.go
A	util/system/atime_windows.go
A	util/testutil/workers/sysprocattr_unix.go
A	util/testutil/workers/sysprocattr_windows.go
A	util/tracing/detect/delegated/delegated_test.go

```