# AGENTS.md

AVIO Logger is a Mule SDK extension whose XML configuration and structured log output are consumed by Mule applications and log pipelines.

## Commands

- Use `./mvnw` from the root; this is one Maven `mule-extension`, not a reactor. The wrapper pins Maven 3.9.16, which `avio-mule-modules-parent` requires (its enforcer rule rejects anything below 3.9.8).
- Run on JDK 8 to match the shared CI build. Check the active JDK and Maven with `./mvnw --version`.
- Resolve dependencies and install the plugin in the local Maven repository: `./mvnw -B -q install`.
- Before finishing, mirror the build steps delegated by [build.yml](.github/workflows/build.yml): `./mvnw --no-transfer-progress compile`, then `./mvnw --no-transfer-progress --batch-mode verify`.
  `verify` is the full build and test gate; `compile` checks Java compilation and includes the inherited Spotless check.
- Formatting check only: `./mvnw spotless:check`.
- One JUnit method without running the Mule artifact test: `./mvnw test '-Dtest=CustomLoggerUtilsTest#initLogger'`.
- If dependency resolution fails, check Maven access to the Mule EE repository before changing the POM; CI enables that repository for the compression and cryptography plugins.

## Repo layout

- [Extension entry point](src/main/java/com/avioconsulting/mule/logger/internal/CustomLoggerExtension.java) and [configuration](src/main/java/com/avioconsulting/mule/logger/internal/config/CustomLoggerConfiguration.java) define the SDK model, including which operation classes are exposed.
- [Parameter types](src/main/java/com/avioconsulting/mule/logger/api/processor) are shared by the SDK model and the exported Java package.
- [Notification listeners](src/main/java/com/avioconsulting/mule/logger/internal/listeners) handle pipeline and flow-ref events separately. [Registry bootstrap](src/main/resources/META-INF/org/mule/runtime/core/config/registry-bootstrap.properties) wires in their shared configuration service.
- Edit the annotated Java or `pom.xml`, not generated files in `target/` or `.flattened-pom.xml`. Inspect `target/classes/META-INF/mule-artifact/mule-artifact.json` after building to check the plugin's exports and minimum runtime.

## Public API rules

- The plugin descriptor exports only `com.avioconsulting.mule.logger.api.processor`. Java classes under `internal` are not exported, but their SDK annotations and operation signatures still define the downstream `avio-logger` XML contract.
- Ask first before breaking binary compatibility in exported Java types or changing XML element/attribute names, required parameters, defaults, or expression support. Existing apps may depend on parameter names even when Java types do not change.
- Treat emitted field names, nesting, and Log4j message type as compatibility surfaces too. Ask first before breaking either the current or V1-compatible format; downstream layouts and parsers can depend on both.
- Keep Java 8 source and API compatibility. The extension declares Java 8, 11, and 17 support; the packaged minimum Mule version is 4.3.0. These are separate declarations, not a guarantee that every Mule/JDK pairing works.
- Keep `log4j-core` runtime-provided as in `pom.xml`; the separate Log4j test JAR is not a shipping dependency.

## Behavior to preserve

- In [CustomLogger](src/main/java/com/avioconsulting/mule/logger/internal/CustomLogger.java), keep payload resolution behind the log-level guard; evaluating the expression can materialize a payload even when nothing is logged.
- For payload changes, check both formatter branches. Only the current branch invokes payload transformation, and only when a `StreamingHelper` is supplied. [PayloadTransformer](src/main/java/com/avioconsulting/mule/logger/internal/utils/PayloadTransformer.java) compresses before encrypting and Base64-encodes the transformed bytes.
- Check `writeLog` when changing appender behavior: `avio.logger.useMapMessage` takes precedence over `formatAsJson`; otherwise the default is `ObjectMessage`.
- For notification changes, preserve the registration guard in `CustomLoggerConfiguration.start()`: multiple logger configs must not register duplicate pipeline or flow-ref listeners.
- The `log` operation receives its config via `@Config`; the timer reads it from `CustomLoggerRegistrationService`. Check both paths when changing config startup.
- Keep the flow-log configuration lookup keyed by flow name; `CustomLoggerConfiguration` builds the lookup when starting with flow logs enabled.
- In [the timer scope](src/main/java/com/avioconsulting/mule/logger/internal/CustomLoggerTimerScopeOperations.java), preserve the chain's success result and original error, including when no logger config is available.

## Tests

- Use [the JUnit tests](src/test/java/com/avioconsulting/mule/logger) for focused changes. `CustomLoggerOperationTest` covers the payload transformation combinations; `CustomLoggerTest` exercises format and trace-context paths.
- Use [the Mule XML fixture](src/test/resources/custom-logger-config.xml) with `CustomLoggerArtifactTest` for SDK wiring and event behavior. A unit test calling a Java method does not validate the Mule XML.
- `testLoggerConfigForCorrelationId` currently asserts only that the flow returns an event. If changing correlation IDs, assert on the emitted log rather than relying on that smoke test.
- The artifact test uses [an async Log4j test appender](src/test/resources/log4j2-test.xml) that writes `unit-test.log`. The flow-ref test is ignored because shared-file cleanup interferes with suite assertions; a green build does not cover it.

## Docs

- For an approved DSL or output change, update the affected examples in [README.md](README.md) and the Mule XML fixture where applicable. The Studio screenshots live in [src/main/docs/images](src/main/docs/images); the root `docs/` is ignored.

## AI issue maintenance

- There are no repository issue templates. For a bug, ask only for missing details that block analysis: logger, Mule runtime, and Java versions; minimal `avio-logger` and Log4j configuration; and expected versus actual behavior. Use synthetic payloads and redact credentials, customer data, and sensitive log details.
- Classify issues as `bug` (unexpected behavior), `enhancement` (new or improved behavior), or `question` (usage guidance). `ai-triaged`, `need information`, and `needs-triage` are workflow markers, not classifications.
- In Analyze, inspect repository evidence without editing files or running project code. Separate confirmed behavior from hypotheses and propose focused regression tests.
- Do not request `@claude fix` until the shared runner can resolve the authenticated Mule EE dependencies through an approved process and pass credential-free, network-isolated `./mvnw -B -o verify`. An offline check or draft PR does not replace CI. Before merging a bot-authored fix, have a maintainer run trusted CI on the exact PR head and review the diff.

## Commits & PRs

- Use a descriptive conventional prefix such as `feat:`, `fix:`, or `chore:` for release-visible changes; [jreleaser.yml](jreleaser.yml) uses the conventional-commits changelog preset.
- [CODEOWNERS](CODEOWNERS) requests review from the AVIO MuleSoft Frameworks team for all paths.

## Ask first

- Ask before changing the wrapper, parent/plugin versions, Java baseline, or release/signing configuration. `pom.xml` owns the project version; the shared CI workflow coordinates Maven Central publication and post-release work.
- Do not use [deploy-to-exchange.sh](deploy-to-exchange.sh) for local verification. It uses the `exchange` profile to publish and deliberately skips tests.
