---
url: https://turborepo.dev/docs/reference/system-environment-variables
title: "System environment variables"
description: "Learn about system variables used by Turborepo."
access_date: 2026-12-16T19:22:06.929Z
current_date: 2026-12-16T19:22:06.929Z
---

> For an index of all documentation, see [/llms.txt](https://turborepo.dev/llms.txt).

By setting certain environment variables, you can change Turborepo's behavior. This can be useful for creating specific configurations for different environments and machines.

System environment variables are always overridden by flag values provided directly to your `turbo` commands.

<table id="system-environment-variables-table">
  <thead>
    <tr>
      <th>
        Variable
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr id="force_color">
      <td>
        <code>
          FORCE\_COLOR
        </code>
      </td>

      <td>
        Forces color to be shown in terminal logs
      </td>
    </tr>

    <tr id="no_color">
      <td>
        <code>
          NO\_COLOR
        </code>
      </td>

      <td>
        When set to any non-empty value, suppresses color in terminal logs,
        including task output, like

        <a href="/docs/reference#--no-color">
          <code>
            \--no-color
          </code>
        </a>

        . <code>FORCE\_COLOR</code> takes precedence.
      </td>
    </tr>

    <tr id="turbo_api">
      <td>
        <code>
          TURBO\_API
        </code>
      </td>

      <td>
        Set the base URL for
        <a href="/docs/core-concepts/remote-caching">Remote Cache</a>.
      </td>
    </tr>

    <tr id="turbo_binary_path">
      <td>
        <code>
          TURBO\_BINARY\_PATH
        </code>
      </td>

      <td>
        Manually set the path to the <code>turbo</code> binary. By default,
        <code>turbo</code> will automatically discover the binary so you should
        only use this in rare circumstances.
      </td>
    </tr>

    <tr id="turbo_cache">
      <td>
        <code>
          TURBO\_CACHE
        </code>
      </td>

      <td>
        Control reading and writing for cache sources. Uses the same syntax as
        <a href="/docs/reference/run#--cache-options"><code>--cache</code></a>.
      </td>
    </tr>

    <tr id="turbo_cache_dir">
      <td>
        <code>
          TURBO\_CACHE\_DIR
        </code>
      </td>

      <td>
        <span>
          Sets the cache directory, similar to using
        </span>

        <code>
          [--cache-dir](run.md#--cache-dir-path)
        </code>

        <span>
          flag.
        </span>
      </td>
    </tr>

    <tr id="turbo_cache_max_age">
      <td>
        <code>
          TURBO\_CACHE\_MAX\_AGE
        </code>
      </td>

      <td>
        Maximum age of local cache entries before automatic eviction.
        Accepts a human-readable duration string (e.g. <code>7d</code>,
        <code>24h</code>, <code>2w</code>). See
        <a href="/docs/reference/configuration#cachemaxage"><code>cacheMaxAge</code></a>.
      </td>
    </tr>

    <tr id="turbo_cache_max_size">
      <td>
        <code>
          TURBO\_CACHE\_MAX\_SIZE
        </code>
      </td>

      <td>
        Maximum total size of the local filesystem cache. When exceeded, the
        oldest entries are evicted. Accepts a human-readable size string (e.g.
        <code>10GB</code>, <code>500MB</code>). See
        <a href="/docs/reference/configuration#cachemaxsize"><code>cacheMaxSize</code></a>.
      </td>
    </tr>

    <tr id="turbo_ci_vendor_env_key">
      <td>
        <code>
          TURBO\_CI\_VENDOR\_ENV\_KEY
        </code>
      </td>

      <td>
        <span>Set a prefix for environment variables that you want</span>
        <strong> excluded</strong> <span>from</span> [Framework
        Inference](../crafting-your-repository/using-environment-variables.md#framework-inference).

        <div />

        <strong>NOTE</strong>: This does not need to be set by the user and
        should be configured automatically by supported platforms.
      </td>
    </tr>

    <tr id="turbo_dangerously_disable_package_manager_check">
      <td>
        <code>
          TURBO\_DANGEROUSLY\_DISABLE\_PACKAGE\_MANAGER\_CHECK
        </code>
      </td>

      <td>
        Disable package manager declaration checks in root <code>package.json</code>.

        <div />

        You may run into [errors and unexpected caching
        behavior](run.md#--dangerously-disable-package-manager-check)
        when disabling this check. Use <code>true</code>
        or <code>1</code> to disable.
      </td>
    </tr>

    <tr id="turbo_download_local_enabled">
      <td>
        <code>
          TURBO\_DOWNLOAD\_LOCAL\_ENABLED
        </code>
      </td>

      <td>
        Enables global <code>turbo</code> to install the correct local version
        if one is not found.
      </td>
    </tr>

    <tr id="turbo_env_mode">
      <td>
        <code>
          TURBO\_ENV\_MODE
        </code>
      </td>

      <td>
        <span>
          Sets the environment mode, similar to using the
        </span>

        <code>
          [--env-mode](run.md#--env-mode-option)
        </code>

        <span>
          flag.
        </span>
      </td>
    </tr>

    <tr id="turbo_experimental_trace">
      <td>
        <code>
          TURBO\_EXPERIMENTAL\_TRACE
        </code>
      </td>

      <td>
        Set to <code>1</code> or <code>true</code> to enable the experimental

        <a href="/docs/reference/trace">
          <code>
            turbo trace
          </code>
        </a>

        command. Only read from the environment: it is not a
        <code>turbo.json</code> key and not an input to task hashes.
      </td>
    </tr>

    <tr id="turbo_force">
      <td>
        <code>
          TURBO\_FORCE
        </code>
      </td>

      <td>
        Set to <code>true</code> to force all tasks to run in full, opting out
        of all caching.
      </td>
    </tr>

    <tr id="turbo_global_warning_disabled">
      <td>
        <code>
          TURBO\_GLOBAL\_WARNING\_DISABLED
        </code>
      </td>

      <td>
        Disable warning when global <code>turbo</code> cannot find a local
        version to use.
      </td>
    </tr>

    <tr id="turbo_print_version_disabled">
      <td>
        <code>
          TURBO\_PRINT\_VERSION\_DISABLED
        </code>
      </td>

      <td>
        Disable printing the version of <code>turbo</code> that is being
        executed.
      </td>
    </tr>

    <tr id="turbo_log_file">
      <td>
        <code>
          TURBO\_LOG\_FILE
        </code>
      </td>

      <td>
        Write structured JSON logs to a file. Set to <code>1</code> or
        <code>true</code> for the default location (
        <code>.turbo/logs/\<timestamp>.json</code>), or provide a custom
        file path. Equivalent to the
        <a href="/docs/reference/run#--log-file-path">--log-file</a> flag.
      </td>
    </tr>

    <tr id="turbo_log_order">
      <td>
        <code>
          TURBO\_LOG\_ORDER
        </code>
      </td>

      <td>
        <span>
          Set the
        </span>

        <a href="/docs/reference/run#--log-order-option">
          log order
        </a>

        <span>
          . Allowed values are
        </span>

        <code>
          grouped
        </code>

        <span>
          and
        </span>

        <code>
          default
        </code>

        <span>
          .
        </span>
      </td>
    </tr>

    <tr id="turbo_login">
      <td>
        <code>
          TURBO\_LOGIN
        </code>
      </td>

      <td>
        Set the URL used to log in to [Remote
        Cache](../core-concepts/remote-caching.md).

        <div />

        Only needed for self-hosted Remote Caches that implement an endpoint
        that dynamically creates tokens.
      </td>
    </tr>

    <tr id="turbo_no_update_notifier">
      <td>
        <code>
          TURBO\_NO\_UPDATE\_NOTIFIER
        </code>
      </td>

      <td>
        Remove the update notifier that appears when a new version of
        <code>turbo</code>is available.

        <div />

        You can also use
        <code>NO\_UPDATE\_NOTIFIER</code> per ecosystem convention.
      </td>
    </tr>

    <tr id="turbo_platform_env">
      <td>
        <code>
          TURBO\_PLATFORM\_ENV
        </code>
      </td>

      <td>
        A CSV of environment variable keys that are configured in a supported CI
        environment (Vercel).

        <div />

        <strong>NOTE</strong>: This variable is meant for
        platforms looking to implement zero-configuration environment variables.
        You are not meant to use this variable as an end user.
      </td>
    </tr>

    <tr id="turbo_platform_env_disabled">
      <td>
        <code>
          TURBO\_PLATFORM\_ENV\_DISABLED
        </code>
      </td>

      <td>
        <span>
          Disable checking environment variables configured in your
        </span>

        <code>
          turbo.json
        </code>

        <span>
          against those set on your supported platform
        </span>
      </td>
    </tr>

    <tr id="turbo_preflight">
      <td>
        <code>
          TURBO\_PREFLIGHT
        </code>
      </td>

      <td>
        Enables sending a preflight request before every cache artifact and
        analytics request. The follow-up upload and download will follow
        redirects. Only applicable when
        <a href="/docs/core-concepts/remote-caching">Remote Caching</a> is
        configured.
      </td>
    </tr>

    <tr id="turbo_remote_cache_read_only">
      <td>
        <code>
          TURBO\_REMOTE\_CACHE\_READ\_ONLY
        </code>
      </td>

      <td>
        Prevent writing to the
        <a href="/docs/core-concepts/remote-caching">Remote Cache</a> - but
        still allow reading.
      </td>
    </tr>

    <tr id="turbo_remote_cache_signature_key">
      <td>
        <code>
          TURBO\_REMOTE\_CACHE\_SIGNATURE\_KEY
        </code>
      </td>

      <td>
        Sign artifacts with a secret key. Must be at least 32 bytes when [`futureFlags.longerSignatureKey`](configuration.md#longersignaturekey) is enabled. For more information, visit [the Artifact Integrity section](../core-concepts/remote-caching.md#artifact-integrity-and-authenticity-verification).
      </td>
    </tr>

    <tr id="turbo_remote_cache_timeout">
      <td>
        <code>
          TURBO\_REMOTE\_CACHE\_TIMEOUT
        </code>
      </td>

      <td>
        Set a timeout in seconds for <code>turbo</code> to get artifacts from
        <a href="/docs/core-concepts/remote-caching">Remote Cache</a>.
      </td>
    </tr>

    <tr id="turbo_remote_cache_upload_timeout">
      <td>
        <code>
          TURBO\_REMOTE\_CACHE\_UPLOAD\_TIMEOUT
        </code>
      </td>

      <td>
        Set a timeout in seconds for <code>turbo</code> to upload artifacts to
        <a href="/docs/core-concepts/remote-caching">Remote Cache</a>.
      </td>
    </tr>

    <tr id="turbo_remote_only">
      <td>
        <code>
          TURBO\_REMOTE\_ONLY
        </code>
      </td>

      <td>
        Always ignore the local filesystem cache for all tasks.
      </td>
    </tr>

    <tr id="turbo_root_turbo_json">
      <td>
        <code>
          TURBO\_ROOT\_TURBO\_JSON
        </code>
      </td>

      <td>
        Use the <code>turbo.json</code> located at the provided path instead of
        the one at the root of the repository.
      </td>
    </tr>

    <tr id="turbo_run_summary">
      <td>
        <code>
          TURBO\_RUN\_SUMMARY
        </code>
      </td>

      <td>
        Generate a <a href="/docs/reference/run#--summarize">Run Summary</a>
        when you run tasks.
      </td>
    </tr>

    <tr id="turbo_scm_base">
      <td>
        <code>
          TURBO\_SCM\_BASE
        </code>
      </td>

      <td>
        Base used by <code>--affected</code> and
        <code>turbo query affected</code> when calculating what has changed from
        <code>base...head</code>
      </td>
    </tr>

    <tr id="turbo_scm_head">
      <td>
        <code>
          TURBO\_SCM\_HEAD
        </code>
      </td>

      <td>
        Head used by <code>--affected</code> and
        <code>turbo query affected</code> when calculating what has changed from
        <code>base...head</code>
      </td>
    </tr>

    <tr id="turbo_setup_host_tools">
      <td>
        <code>
          TURBO\_SETUP\_HOST\_TOOLS
        </code>
      </td>

      <td>
        Lists runtimes that <code>turbo setup</code> prefers to reuse from
        <code>PATH</code>. Separate names with commas, for example
        <code>node,python,go,rust</code>. If a runtime is missing or incompatible,
        Turbo provisions the version the repository requires. Run setup again if a
        runtime that Turbo reused changes.
      </td>
    </tr>

    <tr id="turbo_team">
      <td>
        <code>
          TURBO\_TEAM
        </code>
      </td>

      <td>
        The account name associated with your repository. When using
        [Vercel Remote Cache](https://vercel.com/docs/monorepos/remote-caching#vercel-remote-cache), this is [your team's slug](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fsettings\&title=Get+team+slug).
      </td>
    </tr>

    <tr id="turbo_teamid">
      <td>
        <code>
          TURBO\_TEAMID
        </code>
      </td>

      <td>
        The account identifier associated with your repository. When using [Vercel Remote Cache](https://vercel.com/docs/monorepos/remote-caching#vercel-remote-cache), this is your team's ID.
      </td>
    </tr>

    <tr id="turbo_token">
      <td>
        <code>
          TURBO\_TOKEN
        </code>
      </td>

      <td>
        The Bearer token for authentication to access
        <a href="/docs/core-concepts/remote-caching">Remote Cache</a>.
      </td>
    </tr>

    <tr id="turbo_tui_scrollback_length">
      <td>
        <code>
          TURBO\_TUI\_SCROLLBACK\_LENGTH
        </code>
      </td>

      <td>
        Number of lines to keep in scrollback for each task in the terminal
        UI. Defaults to <code>2048</code>.
      </td>
    </tr>

    <tr id="turbo_ui">
      <td>
        <code>
          TURBO\_UI
        </code>
      </td>

      <td>
        Enables TUI when passed true or 1, disables when passed false or 0.
      </td>
    </tr>

    <tr id="turbo_watch_startup_timeout">
      <td>
        <code>
          TURBO\_WATCH\_STARTUP\_TIMEOUT
        </code>
      </td>

      <td>
        Number of seconds <code>turbo watch</code> waits for the file watcher
        to become ready before failing. Defaults to <code>120</code>.
      </td>
    </tr>

    <tr id="turbo_concurrency">
      <td>
        <code>
          TURBO\_CONCURRENCY
        </code>
      </td>

      <td>
        Controls [concurrency](run.md#--concurrency-number--percentage) settings in run or watch mode.
      </td>
    </tr>

    <tr id="turbo_sso_login_callback_port">
      <td>
        <code>
          TURBO\_SSO\_LOGIN\_CALLBACK\_PORT
        </code>
      </td>

      <td>
        Override the default port (9789) used for the SSO login callback server
        during authentication.
      </td>
    </tr>
  </tbody>
</table>

## Environment variables in tasks

Turborepo will make the following environment variables available within your tasks while they are executing:

| Variable       | Description                                                                                                                                          |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TURBO_HASH`   | The hash of the currently running task.                                                                                                              |
| `TURBO_IS_TUI` | When using the [TUI](configuration.md#ui), this variable is set to `true`.                                                              |
| `TURBO_IS_MFE` | When using the [microfrontends](../guides/microfrontends.md), this variable is set to the port defined in `microfrontends.json` for the application. |

---

For a semantic overview of all documentation, see [/sitemap.md](https://turborepo.dev/sitemap.md)

For an index of all available documentation, see [/llms.txt](https://turborepo.dev/llms.txt)

For agent-facing discovery, including API and MCP surfaces, see [/agents.md](https://turborepo.dev/agents.md)
