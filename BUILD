load(
    "@com_googlesource_gerrit_bazlets//:gerrit_plugin.bzl",
    "gerrit_plugin",
    "gerrit_plugin_tests",
)

gerrit_plugin(
    plugin = "its-phabricator",
    srcs = glob(["src/main/java/**/*.java"]),
    manifest_entries = [
        "Gerrit-Module: com.googlesource.gerrit.plugins.its.phabricator.PhabricatorModule",
        "Gerrit-ReloadMode: reload",
        "Implementation-Title: Plugin its-phabricator",
        "Implementation-URL: https://gerrit.googlesource.com/plugins/its-phabricator",
    ],
    resources = glob(["src/main/**/*"]),
    deps = [
        "//plugins/its-base",
    ],
)

gerrit_plugin_tests(
    name = "its_phabricator_tests",
    srcs = glob(["src/test/java/**/*.java"]),
    plugin = "its-phabricator",
    tags = ["its-phabricator"],
    deps = ["//plugins/its-base:its-base_tests-utils",],
)
