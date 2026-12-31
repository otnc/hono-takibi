# Changelog

## [0.39.0](https://github.com/otnc/hono-takibi/compare/v0.38.5...v0.39.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* **zod:** an int64 out of a JSON document is handed out as a number, so a response that has one is typed and `c.json()` takes it ([#769](https://github.com/otnc/hono-takibi/issues/769))
* **config:** the `package` of an output says its package, and no `package.json` is looked for ([#734](https://github.com/otnc/hono-takibi/issues/734))
* **hooks:** generate angular-query hooks for @tanstack/angular-query ([#551](https://github.com/otnc/hono-takibi/issues/551))

### Features

* **client:** generate the Hono client, split routes by group, and validate wire values as the spec says ([0c4c66c](https://github.com/otnc/hono-takibi/commit/0c4c66c43796dc71e071c5b87e460ed8b7e5f678))
* **config:** the `package` of an output says its package, and no `package.json` is looked for ([#734](https://github.com/otnc/hono-takibi/issues/734)) ([5051718](https://github.com/otnc/hono-takibi/commit/505171830b20dd97e3f65ee0ed0ff6306ae6b9de))
* **docs:** the docs are formatted with oxfmt, and `file` and a schema emitter module do one thing each ([#739](https://github.com/otnc/hono-takibi/issues/739)) ([ae0379a](https://github.com/otnc/hono-takibi/commit/ae0379a82b3a8f2a56b55ca0892b8ea4866f9892))
* export generate, to run a config from a program ([6d5e5f5](https://github.com/otnc/hono-takibi/commit/6d5e5f5d3dc7545dfc94885c1fdd597555914010))
* export generate, to run a config from a program ([b1fd539](https://github.com/otnc/hono-takibi/commit/b1fd5393ccc787c9d119269f014a29d52d808528))
* **hooks:** generate angular-query hooks for @tanstack/angular-query ([#551](https://github.com/otnc/hono-takibi/issues/551)) ([09bdfa5](https://github.com/otnc/hono-takibi/commit/09bdfa5fe4d4e817bd0f355a12b97ea6c914e411))
* **template:** name handler files in kebab case, by the first path segment ([#512](https://github.com/otnc/hono-takibi/issues/512)) ([db5ec8f](https://github.com/otnc/hono-takibi/commit/db5ec8f3070624f17d18f5e82ee311e09c5ea08a))
* **template:** with a # pathAlias, write fully specified imports so the output runs on Node ([#549](https://github.com/otnc/hono-takibi/issues/549)) ([1927c3e](https://github.com/otnc/hono-takibi/commit/1927c3ed9447e40762ffdb829e478da5d8396c75))
* **website:** run the generated mock behind a Scalar API reference in the playground ([5108647](https://github.com/otnc/hono-takibi/commit/5108647b29cfe0359064403c8f7caf7fd5ec546e))


### Bug Fixes

* 447: patternProperties with additionalProperties: false rejects pattern keys ([a96256f](https://github.com/otnc/hono-takibi/commit/a96256fa60ce8931de043ed6f074074d1e9eb43b))
* accept a URL as the CLI input, encode x-dependentSchemas-message once, run the website e2e on package changes ([#637](https://github.com/otnc/hono-takibi/issues/637)) ([f98c9a7](https://github.com/otnc/hono-takibi/commit/f98c9a739db65d6755610caf43909ba53b88599b))
* **client:** skip an `x-` extension of `paths`, and read a parameter `$ref` wherever it points ([#715](https://github.com/otnc/hono-takibi/issues/715)) ([5579350](https://github.com/otnc/hono-takibi/commit/557935048eb3f03eb8bcabe619450b54f1bdce75))
* **cli:** keep --watch following the documents it generates from ([f25ff20](https://github.com/otnc/hono-takibi/commit/f25ff20c2f4f14bf4200d37295cf3204a12a69b0))
* colliding security scheme names ([#434](https://github.com/otnc/hono-takibi/issues/434)); lint hardening ([db3e7f4](https://github.com/otnc/hono-takibi/commit/db3e7f4b10b23ce33903eb8444353b7a43c9115a))
* **components:** tell apart security schemes whose names make one identifier ([#434](https://github.com/otnc/hono-takibi/issues/434)) ([4b12d55](https://github.com/otnc/hono-takibi/commit/4b12d55dd1a8057758b85cb6371ef2b006522d75))
* **config:** accept a same-origin path such as `/api` as `client.baseUrl` ([#700](https://github.com/otnc/hono-takibi/issues/700)) ([c753e89](https://github.com/otnc/hono-takibi/commit/c753e8910f66d6fbd9a3886c5222796b86e6773e))
* **config:** keep a filter's own message under effect 4.0.6 ([1d7d4bd](https://github.com/otnc/hono-takibi/commit/1d7d4bddec17785d5937136d81f88ed55c803244))
* **deps:** update dependency @effect/platform-node to v4.1.4 ([#474](https://github.com/otnc/hono-takibi/issues/474)) ([c2237cc](https://github.com/otnc/hono-takibi/commit/c2237cccad4a1276a6323ec733f4f58fd1b18c37))
* **deps:** update dependency @effect/platform-node to v4.1.5 ([#659](https://github.com/otnc/hono-takibi/issues/659)) ([cfb21d0](https://github.com/otnc/hono-takibi/commit/cfb21d0d33510d34d21c95f48a378e127bcbb82b))
* **deps:** update dependency @effect/platform-node to v4.1.7 ([#703](https://github.com/otnc/hono-takibi/issues/703)) ([5d44321](https://github.com/otnc/hono-takibi/commit/5d44321ddfb019f66cd4164daf1bed787fd4d642))
* **deps:** update dependency effect to v4.1.4 ([2b34839](https://github.com/otnc/hono-takibi/commit/2b3483988ebf0b76302decf69fbff9cf4f6139b8))
* **deps:** update dependency effect to v4.1.4 ([5f3cb95](https://github.com/otnc/hono-takibi/commit/5f3cb95562851935980cd8b7aa10baa172077060))
* **deps:** update dependency effect to v4.1.5 ([#660](https://github.com/otnc/hono-takibi/issues/660)) ([dd363b9](https://github.com/otnc/hono-takibi/commit/dd363b99cae477c17a33212d5f87f18c27cd38e1))
* **deps:** update dependency effect to v4.1.7 ([#704](https://github.com/otnc/hono-takibi/issues/704)) ([0a4dc81](https://github.com/otnc/hono-takibi/commit/0a4dc810a784527830be9b3348da428f6c36ebbe))
* **deps:** update dependency oxfmt to ^0.78.0 ([2e0a777](https://github.com/otnc/hono-takibi/commit/2e0a77721feedfdf6295905d2288a140dd0a36bc))
* **deps:** update dependency oxfmt to ^0.78.0 ([cbd224f](https://github.com/otnc/hono-takibi/commit/cbd224f755d4874e85fe5595b947b4600cf23059))
* **docs:** escape a pipe after a backslash, link brackets and scheme names in the aside ([#670](https://github.com/otnc/hono-takibi/issues/670)) ([940a941](https://github.com/otnc/hono-takibi/commit/940a941cb68082937967a5b6656157075dabf2f1))
* five generator bugs from the review ([#605](https://github.com/otnc/hono-takibi/issues/605), [#606](https://github.com/otnc/hono-takibi/issues/606), [#607](https://github.com/otnc/hono-takibi/issues/607), [#610](https://github.com/otnc/hono-takibi/issues/610), [#631](https://github.com/otnc/hono-takibi/issues/631)) ([#641](https://github.com/otnc/hono-takibi/issues/641)) ([5dfafff](https://github.com/otnc/hono-takibi/commit/5dfafff2154feb426edfbb1c9e988a439c047c62))
* four small generator bugs from the 0.35.3 review ([#595](https://github.com/otnc/hono-takibi/issues/595), [#599](https://github.com/otnc/hono-takibi/issues/599), [#602](https://github.com/otnc/hono-takibi/issues/602), [#603](https://github.com/otnc/hono-takibi/issues/603)) ([#620](https://github.com/otnc/hono-takibi/issues/620)) ([6c2d9c9](https://github.com/otnc/hono-takibi/commit/6c2d9c95b15cb074d3d94ef6e6071b6e20bdb98a))
* **generator:** answer with code, not an exception, for x-coerce beside x-stringbool, a malformed percent-encoded $ref and an undefined schema ([5dd4a4d](https://github.com/otnc/hono-takibi/commit/5dd4a4d5477280b7840d7a3744aff136367e130d))
* **generator:** compile every pattern, write only Parameter Object keys, walk undeclared keys without an empty list, accept a URL input, and refuse Swagger 2.0 ([8de5465](https://github.com/otnc/hono-takibi/commit/8de5465f077be7e8dc5e6402b3ba24e911f61890))
* **generator:** compile every pattern, write only Parameter Object keys, walk undeclared keys without an empty list, accept a URL input, and refuse Swagger 2.0 ([d3212c6](https://github.com/otnc/hono-takibi/commit/d3212c6553bf2daa5695a0caa98ec8def1ae6a79))
* **generator:** keep the type of an allOf with a description-only member, write only typed Schema Object values, read a components-only 3.1 document, and give a connection attempt two seconds ([2e286ac](https://github.com/otnc/hono-takibi/commit/2e286ac4b743e696c90bc304ac4f4ce372a1f8f8))
* **generator:** keep the type of an allOf with a description-only member, write only typed Schema Object values, read a components-only 3.1 document, and give a connection attempt two seconds ([7fed2c9](https://github.com/otnc/hono-takibi/commit/7fed2c938d422b6947a2b9ffb4acdc949080c968))
* **generator:** paths-less documents, \x{HHHH} patterns, untyped objects, object defaults, a compiling mock, and faster large runs ([8290f9f](https://github.com/otnc/hono-takibi/commit/8290f9f3356c9c0f188c956be2af138a1708e956))
* **generator:** read a document without paths, write \x{HHHH} as \uHHHH, emit an untyped object as z.object(), and keep an object default to its declared keys ([d616305](https://github.com/otnc/hono-takibi/commit/d616305c1bf687ebb75a62c478ec760023ea8f4e))
* **generator:** read a file's MIME types and size as z.toJSONSchema() writes them, and state them in the document ([f8b6c07](https://github.com/otnc/hono-takibi/commit/f8b6c07396fd14ae613f6e42c6358f54bf3941d1))
* **generator:** tell apart components and paths that make one identifier, and write a default only as a value of its schema ([b4f5b9e](https://github.com/otnc/hono-takibi/commit/b4f5b9e6c4822416c7f15946e24146bf96fdf024))
* **generator:** tell apart components and paths that make one identifier, and write a default only as a value of its schema ([904ad98](https://github.com/otnc/hono-takibi/commit/904ad98a730f4e741efb30207818fed5d1347433))
* **generator:** type circular schemas as the Zod output, keep discriminated unions and route names unique, accept .yml, inline $refs into paths, link components in docs ([6930a0d](https://github.com/otnc/hono-takibi/commit/6930a0d862e75d6d2713fd89e7f9e614e9a8f878))
* **generator:** type circular schemas as the Zod output, keep discriminated unions and route names unique, accept .yml, inline $refs into paths, link components in docs ([873a1cf](https://github.com/otnc/hono-takibi/commit/873a1cfe1eb69a50a74f16c9e9f54a8fe94218e8))
* **generator:** write only Schema Object keys, read defaults through allOf and oneOf, emit headers as schemas, declare recursive and inherited schemas without cycles, and skip x- keys ([5ddbb58](https://github.com/otnc/hono-takibi/commit/5ddbb586da8ca4cb7de65189accc05697cf61e58))
* **hono-takibi:** emit a string schema for type: string beside properties ([5c51712](https://github.com/otnc/hono-takibi/commit/5c517125710d37f63695d2660e09a8dd54dca0ef))
* **hono-takibi:** emit a string schema for type: string beside properties ([ecc0184](https://github.com/otnc/hono-takibi/commit/ecc018406210a49da467e896202741ccf4110637))
* **hono-takibi:** group untyped additionalProperties-only parameters ([da70424](https://github.com/otnc/hono-takibi/commit/da70424cb005a93905d991e27f273de23ce99183))
* **hono-takibi:** group untyped properties with other keywords as objects ([a1341c5](https://github.com/otnc/hono-takibi/commit/a1341c5c033a90a3ce2decf9667d3b2688178ccd))
* **hono-takibi:** read a default on a string type with properties as an object ([7c2ff0a](https://github.com/otnc/hono-takibi/commit/7c2ff0ab3629bf2a9dbb69e5d4a9ab419bcea038))
* **hooks:** coalesce 204/205 query responses to null in TanStack Query hooks ([#778](https://github.com/otnc/hono-takibi/issues/778)) ([33ac52c](https://github.com/otnc/hono-takibi/commit/33ac52cae2672ca8dc625f44fdfe28e840871549))
* **hooks:** escape a path that contains ' in the query keys ([#553](https://github.com/otnc/hono-takibi/issues/553)) ([05c192c](https://github.com/otnc/hono-takibi/commit/05c192c965c9d4cd6f9cd6a9446b22cc84951588))
* **hooks:** keep the method in the hook names of `GET /` ([#690](https://github.com/otnc/hono-takibi/issues/690)) ([bcbaa2a](https://github.com/otnc/hono-takibi/commit/bcbaa2a7e6125abedcc18eecedc8dbd2ad0bf417))
* **hooks:** number a prefix key getter whose name is taken ([#536](https://github.com/otnc/hono-takibi/issues/536)) ([#561](https://github.com/otnc/hono-takibi/issues/561)) ([62f67d2](https://github.com/otnc/hono-takibi/commit/62f67d2ea5c05ddccf8324b9139d88665cb4f461))
* **hooks:** number an operation whose hook names an earlier operation declares ([#687](https://github.com/otnc/hono-takibi/issues/687)) ([2dfc20b](https://github.com/otnc/hono-takibi/commit/2dfc20b7fbdea88ab3373719445976b07ad2309b))
* **lint:** make the leaf-module import rule fire ([#692](https://github.com/otnc/hono-takibi/issues/692)) ([4695dae](https://github.com/otnc/hono-takibi/commit/4695dae6631041d913cf95b37622c42750bdd082))
* **mock, hooks:** type each mock function by its schema, and spell out the vue-query type arguments ([f132216](https://github.com/otnc/hono-takibi/commit/f13221676d65e1010c5d9c2f8e0cd7ed9a5afd7f))
* **mock:** check `Authorization` for every http scheme and openIdConnect ([#672](https://github.com/otnc/hono-takibi/issues/672)) ([cad4206](https://github.com/otnc/hono-takibi/commit/cad4206161bf51952af6cc73c42013ac07b10490))
* **mock:** honor array item restrictions and conditional lengths ([#799](https://github.com/otnc/hono-takibi/issues/799)) ([8cae5e2](https://github.com/otnc/hono-takibi/commit/8cae5e2cecabccfb933eed64b1a98e4384834b12))
* **mock:** honor minItems when array items are omitted or true ([#788](https://github.com/otnc/hono-takibi/issues/788)) ([d6db7bb](https://github.com/otnc/hono-takibi/commit/d6db7bb3840fc5b83332c7ef26084717b3354ca1))
* **mock:** leave an absent optional property out, pin every authored example to its type, and answer the first status an operation declares ([bb4bc54](https://github.com/otnc/hono-takibi/commit/bb4bc54cfb7e4f49fa766982468d41f48bea5a75))
* name every group after its resource and put readonly on containers only ([d202418](https://github.com/otnc/hono-takibi/commit/d202418544a8ecec7c34ece3b7673ef8c2c51709))
* name every group after its resource, readonly on containers only (0.20.0) ([2c44ef3](https://github.com/otnc/hono-takibi/commit/2c44ef3d472772eeb255636517cc9a3a970f38a7))
* **openapi:** an operation and a response keep their x-* extensions, so the served document has x-internal and x-codeSamples ([#768](https://github.com/otnc/hono-takibi/issues/768)) ([72f1035](https://github.com/otnc/hono-takibi/commit/72f10355a93d4e6521d33c60dff6c08a23b46807))
* **openapi:** declare a path template parameter the document does not declare where the document is read ([#685](https://github.com/otnc/hono-takibi/issues/685)) ([ee91760](https://github.com/otnc/hono-takibi/commit/ee917605f0922360764cbc895855600aa801887f))
* **openapi:** do not set resolveExcludedPathMatcher, whose crawler does not end on cyclic schemas ([72cc6ad](https://github.com/otnc/hono-takibi/commit/72cc6ad1e802eb756e21eeaf6d2475e248bd4650))
* **openapi:** include download error code when reason is missing ([00f41c7](https://github.com/otnc/hono-takibi/commit/00f41c7afd89b23c608ed1b45ae14b23c65432e4))
* **openapi:** include download error code when reason is missing ([b1a9686](https://github.com/otnc/hono-takibi/commit/b1a96868d69f2b583fd7ec5f5adfaedd8971fe20))
* **openapi:** leave a $ref key inside an example, default, const or enum as data ([#432](https://github.com/otnc/hono-takibi/issues/432)) ([1c476be](https://github.com/otnc/hono-takibi/commit/1c476be7317dd305177939f771537f393a79dcfd))
* **openapi:** the served document says type: integer for int32 and uint32, and keeps multipleOf and every format ([#763](https://github.com/otnc/hono-takibi/issues/763)) ([29919b9](https://github.com/otnc/hono-takibi/commit/29919b9468abc81e164cc1c20882c28630e2297a))
* **openapi:** write out a path or webhook that is a `$ref` into `components.pathItems` where the document is read ([#682](https://github.com/otnc/hono-takibi/issues/682)) ([a1092b9](https://github.com/otnc/hono-takibi/commit/a1092b960b4957fb56eede97f3f5a47c5e100eed))
* return code instead of throwing on x-coerce with x-stringbool, malformed $ref encoding and an undefined schema (0.24.0) ([f54aba1](https://github.com/otnc/hono-takibi/commit/f54aba1ffeb7704322eeca1df322487efc3618d9))
* **routes:** declare the path parameters a template names and the document leaves out ([#514](https://github.com/otnc/hono-takibi/issues/514)) ([9bb41e4](https://github.com/otnc/hono-takibi/commit/9bb41e4b70565567aa40ac2a5131de2ec43e1a66))
* **shared:** compare resolved directories when a file is beside the client ([#626](https://github.com/otnc/hono-takibi/issues/626)) ([7074048](https://github.com/otnc/hono-takibi/commit/70740486f75cf483a5bd5288a2a5507e15b7784b))
* **template:** leave operations without responses out of index.ts ([#545](https://github.com/otnc/hono-takibi/issues/545)) ([#559](https://github.com/otnc/hono-takibi/issues/559)) ([b3dd1eb](https://github.com/otnc/hono-takibi/commit/b3dd1eb193b1ac5b56e5290a7729920af571de5e))
* **template:** with split, read the group of a route from the handler file it lives in ([#628](https://github.com/otnc/hono-takibi/issues/628)) ([dc8fd0d](https://github.com/otnc/hono-takibi/commit/dc8fd0dd8a253d3b8bf3a8ee5a3dbe8c8972b4f9))
* **template:** write the segment index to __index.ts, not over the barrel index.ts ([#557](https://github.com/otnc/hono-takibi/issues/557)) ([dbadbd9](https://github.com/otnc/hono-takibi/commit/dbadbd925cbf46cb69fcee9e015d722ffa408406))
* type output keys, enums and status codes, schema-less response content, api export, digit-led handler names, long handler chains, repeated sibling references ([#525](https://github.com/otnc/hono-takibi/issues/525)) ([c6b3125](https://github.com/otnc/hono-takibi/commit/c6b3125dc0d6f1e4759cf3282814a4cdeb538019))
* type-check contentSchema strings, in-segment path parameters, and GET hooks named like library imports ([#523](https://github.com/otnc/hono-takibi/issues/523)) ([d3de6d1](https://github.com/otnc/hono-takibi/commit/d3de6d1ccd0400400a8f327ebefb28548afca942))
* **type:** apply the null of a nullable allOf member to the whole intersection ([#529](https://github.com/otnc/hono-takibi/issues/529)) ([ad4f053](https://github.com/otnc/hono-takibi/commit/ad4f053b2038eae271896d885415a9737cd69c13))
* **type:** group enum unions in allOf intersections ([#789](https://github.com/otnc/hono-takibi/issues/789)) ([3ffb2af](https://github.com/otnc/hono-takibi/commit/3ffb2afa6a29e1e34ec584c5bb4cb517be8f3872))
* **type:** type a `$ref` into a component property as the routes declare it ([#729](https://github.com/otnc/hono-takibi/issues/729)) ([12fa1f4](https://github.com/otnc/hono-takibi/commit/12fa1f4f20edf45fe9389289adf99b6410e73ea3))
* **type:** write an optional property of a response without `| undefined` ([#695](https://github.com/otnc/hono-takibi/issues/695)) ([bcd948b](https://github.com/otnc/hono-takibi/commit/bcd948bab65f9da62a89e402565c54140a86afcd))
* **type:** write the type output with the writer the Zod output is typed with ([#630](https://github.com/otnc/hono-takibi/issues/630)) ([111cfc0](https://github.com/otnc/hono-takibi/commit/111cfc04a536f86c17143787aeed604b72a87662))
* **type:** write what the Zod schema outputs for allOf, any, patternProperties and untyped media types ([#639](https://github.com/otnc/hono-takibi/issues/639)) ([354ea1e](https://github.com/otnc/hono-takibi/commit/354ea1e0e578a65173e6556dc1814931af0d76f9))
* **vite-plugin:** resolve from Vite's root, track the client output, watch .yml, generate on build ([#624](https://github.com/otnc/hono-takibi/issues/624)) ([1a202f1](https://github.com/otnc/hono-takibi/commit/1a202f157c05a92916768af558f09739556a9077))
* **vite-plugin:** restore missing split files when the input is unchanged ([#800](https://github.com/otnc/hono-takibi/issues/800)) ([ea71ddd](https://github.com/otnc/hono-takibi/commit/ea71ddd808d9e0dd0a11ade239bb60bce99b4c50))
* **zod:** a pattern gets the `u` flag where it changes the match, so `𠮷` and an emoji count as one character ([#760](https://github.com/otnc/hono-takibi/issues/760)) ([1408dac](https://github.com/otnc/hono-takibi/commit/1408dacfded6efb3b4fed5c2dbe8403e58fd056f))
* **zod:** a pattern outside `type: string` is written as a regex literal, so `(?i)` no longer answers 500 ([#759](https://github.com/otnc/hono-takibi/issues/759)) ([bacf2a3](https://github.com/otnc/hono-takibi/commit/bacf2a35f40f6c8c73ba4f2eed669455e29dab9f))
* **zod:** address review round 2 — type-aware lint and knip hints ([#471](https://github.com/otnc/hono-takibi/issues/471)) ([a90ed11](https://github.com/otnc/hono-takibi/commit/a90ed112019235347437348aa8db30943d602576))
* **zod:** an int64 out of a JSON document is handed out as a number, so a response that has one is typed and `c.json()` takes it ([#769](https://github.com/otnc/hono-takibi/issues/769)) ([769bd9e](https://github.com/otnc/hono-takibi/commit/769bd9e75c269a4dfc7b6a30049971dd792fa224))
* **zod:** apply a declared type beside allOf / anyOf / oneOf ([#495](https://github.com/otnc/hono-takibi/issues/495)) ([29a1684](https://github.com/otnc/hono-takibi/commit/29a1684a240bf0b0e8e04439b01f2683bbd6ccea))
* **zod:** apply properties and required beside combinators to objects only ([6e72df3](https://github.com/otnc/hono-takibi/commit/6e72df3c270e6506f8577c3aa871f23ed6515596))
* **zod:** apply properties and required beside combinators to objects only ([a9b4fa6](https://github.com/otnc/hono-takibi/commit/a9b4fa64bb25bc199e166b8ccd0b0063c05884db)), refs [#461](https://github.com/otnc/hono-takibi/issues/461)
* **zod:** apply sibling combinators and strict allOf members, and keep schemas in the document ([#496](https://github.com/otnc/hono-takibi/issues/496)) ([a7330a8](https://github.com/otnc/hono-takibi/commit/a7330a88bca0db3d43bcddca813284f499af17ba))
* **zod:** apply unevaluatedProperties beside anyOf/oneOf unions ([66d5884](https://github.com/otnc/hono-takibi/commit/66d58846d1fbc953c8757a61d39889b813a0b8e9))
* **zod:** apply unevaluatedProperties via z.preprocess, gated on union success ([f9e6524](https://github.com/otnc/hono-takibi/commit/f9e65249d9ffca15eb99afe57d4a3a1cbf5ae824))
* **zod:** ask the `not` beside `type: array` about the raw input ([#678](https://github.com/otnc/hono-takibi/issues/678)) ([0e32ca1](https://github.com/otnc/hono-takibi/commit/0e32ca1a2e745387547de724b149e73e7a94e993))
* **zod:** const, enum and uniqueItems compare a value by its content, so the order of the keys no longer changes the answer ([#761](https://github.com/otnc/hono-takibi/issues/761)) ([6100997](https://github.com/otnc/hono-takibi/commit/61009979c012d37402a60116d0b5e2a8c65693f9))
* **zod:** count additionalProperties keys as evaluated for unevaluatedProperties ([e867c95](https://github.com/otnc/hono-takibi/commit/e867c950b47e4fc4c5350feee74839d24c9628d8))
* **zod:** declare a schema pointed at inside a component schema as a component ([#538](https://github.com/otnc/hono-takibi/issues/538)) ([c1ce9a3](https://github.com/otnc/hono-takibi/commit/c1ce9a39af2939765cfa997feae24750fdc242f8))
* **zod:** distribute properties and required into object-accepting branches ([1db805b](https://github.com/otnc/hono-takibi/commit/1db805b8243f595c29da4b4fb5229085aa51a4c9))
* **zod:** distribute sibling shape into nullable/defaulted branches ([#471](https://github.com/otnc/hono-takibi/issues/471)) ([c6aead2](https://github.com/otnc/hono-takibi/commit/c6aead2b0f2d623ae5830924523c2e773fa01610))
* **zod:** distribute the shape into untyped object branches ([a6566c0](https://github.com/otnc/hono-takibi/commit/a6566c068f246c92d62106215ab1ed954d0327c1))
* **zod:** do not write a sibling oneOf / anyOf, not or patternProperties into the document when it copies too much out of the components ([#533](https://github.com/otnc/hono-takibi/issues/533)) ([e031e45](https://github.com/otnc/hono-takibi/commit/e031e456b483d71abb488679b48c4d6e9a62cdbf))
* **zod:** drop the success-gate parse in the unevaluatedProperties check ([#480](https://github.com/otnc/hono-takibi/issues/480)) ([d6a9c73](https://github.com/otnc/hono-takibi/commit/d6a9c7367f7efb6558096511457f1af2e8a84e6d))
* **zod:** group enum elements in circular array types ([33f5fa0](https://github.com/otnc/hono-takibi/commit/33f5fa05ed266964c4e4f5f91b7800344c6ac115))
* **zod:** group enum elements in circular array types ([628fb58](https://github.com/otnc/hono-takibi/commit/628fb58967ca8add3a209b67d8b6c0766c396a7a))
* **zod:** hold only undeclared, unmatched keys to a schema-valued additionalProperties ([#454](https://github.com/otnc/hono-takibi/issues/454)) ([4fd63eb](https://github.com/otnc/hono-takibi/commit/4fd63eb4004691ab3bebea10720e48b1d49909d9))
* **zod:** keep `required` on an object beside `not`, and ask the `not` about the raw input ([#675](https://github.com/otnc/hono-takibi/issues/675)) ([3786af5](https://github.com/otnc/hono-takibi/commit/3786af5802309f9af343a27ef6a3010402a96292))
* **zod:** keep a string default that names a string enum member ([85367fd](https://github.com/otnc/hono-takibi/commit/85367fd2e8da882f4b833791f4b19a9a3ec2a41a))
* **zod:** keep a string default that names a string enum member ([5e0e847](https://github.com/otnc/hono-takibi/commit/5e0e847d719cef0f528ebea4ba0a04bd89c5dd41)), refs [#443](https://github.com/otnc/hono-takibi/issues/443)
* **zod:** keep check-pipe for x-catch branches; distribute allOf $ref nullable members ([#471](https://github.com/otnc/hono-takibi/issues/471)) ([ed6757b](https://github.com/otnc/hono-takibi/commit/ed6757bd4e6bf5d6baf9fd1ba76e2fb4f39b753c))
* **zod:** keep serialisation keys and $defs out of .openapi(), and type a nullable record in a cycle as it is ([5d15696](https://github.com/otnc/hono-takibi/commit/5d15696df080749ae968baf9570eb1e645681ce1))
* **zod:** keep serialisation keys and $defs out of .openapi(), and type a nullable record in a cycle as it is ([f7f143b](https://github.com/otnc/hono-takibi/commit/f7f143bc55cc45f5e5a5b2edb592b06e50e712c3))
* **zod:** keep string checks inside the pipe and read a typeless object's default as an object ([ac572ac](https://github.com/otnc/hono-takibi/commit/ac572ac74236a11321b2ef508cc95bcb8f5557e1))
* **zod:** keep the keywords beside a combinator, call arrow-function messages, compare objects by value ([#643](https://github.com/otnc/hono-takibi/issues/643)) ([c2fbdc0](https://github.com/otnc/hono-takibi/commit/c2fbdc03a0d3673276dba81adbb711241e152c2d))
* **zod:** let `dependentSchemas` and `if` / `then` / `else` see the keys the object does not declare ([#673](https://github.com/otnc/hono-takibi/issues/673)) ([8bfbee2](https://github.com/otnc/hono-takibi/commit/8bfbee29a2fd994d80f4a0f72eb163cd52c337f4))
* **zod:** parse arrow-function messages, await raw-input checks, keep the keywords still dropped beside a combinator, read boolean then / else ([#649](https://github.com/otnc/hono-takibi/issues/649)) ([e8b9821](https://github.com/otnc/hono-takibi/commit/e8b98214bea3d18bee6e8623c7a1708f1d022756))
* **zod:** read a pointer through a $ref on its way ([#537](https://github.com/otnc/hono-takibi/issues/537)) ([74340da](https://github.com/otnc/hono-takibi/commit/74340da081b780bd73df54e03064c47d67bd1b77))
* **zod:** report undeclared keys as unrecognized_keys beside patternProperties ([#449](https://github.com/otnc/hono-takibi/issues/449)) ([ebc3127](https://github.com/otnc/hono-takibi/commit/ebc312797e659cc6a8e226cee0fbf6ffd28c25d0))
* **zod:** report undeclared keys as unrecognized_keys beside patternProperties ([#449](https://github.com/otnc/hono-takibi/issues/449)) ([206f496](https://github.com/otnc/hono-takibi/commit/206f496853e6628a08257a12ab9883589fcd4bd9))
* **zod:** resolve a $ref that points inside a component schema to the schema it names ([#535](https://github.com/otnc/hono-takibi/issues/535)) ([a3b83a2](https://github.com/otnc/hono-takibi/commit/a3b83a2d15370544c0fd66a36293c3923d17d1bc))
* **zod:** schema-valued additionalProperties — pattern-matched keys and the document's required ([#454](https://github.com/otnc/hono-takibi/issues/454)) ([aef34a0](https://github.com/otnc/hono-takibi/commit/aef34a0bdfaadccaa310328a14d18d3e25dbb47a))
* **zod:** spread patternProperties wherever an object has it; state it for parameters ([d5ea2f9](https://github.com/otnc/hono-takibi/commit/d5ea2f940a770d2842a8b01c7ce8e26cfb5dc0b7))
* **zod:** state patternProperties in the generated document ([#452](https://github.com/otnc/hono-takibi/issues/452)) ([f47b143](https://github.com/otnc/hono-takibi/commit/f47b1430c0b7cc151b437062764b31461f08fb6c))
* **zod:** state patternProperties in the generated document ([#452](https://github.com/otnc/hono-takibi/issues/452)) ([8fdee03](https://github.com/otnc/hono-takibi/commit/8fdee0353704fc4cbc9dbbd798d461c50ea52496))
* **zod:** state required: [] beside a schema-valued additionalProperties ([5f8d2d1](https://github.com/otnc/hono-takibi/commit/5f8d2d1f37815cff5407f18c8ed747d8ce15043a))
* **zod:** string checks inside .pipe(), array default on a typeless object ([#430](https://github.com/otnc/hono-takibi/issues/430), [#422](https://github.com/otnc/hono-takibi/issues/422)) ([990f7ed](https://github.com/otnc/hono-takibi/commit/990f7ed0cbc253975bc7e10a693465f2d8e08457))
* **zod:** type the preprocess callback parameter as the union's input type ([4ebcdb1](https://github.com/otnc/hono-takibi/commit/4ebcdb125497187b333cf11d57ca9b8b2a39409e))
* **zod:** write an int64 const / enum / default as the exact bigint, and a default on a `$ref` to an int64 as a bigint ([#680](https://github.com/otnc/hono-takibi/issues/680)) ([e7a5823](https://github.com/otnc/hono-takibi/commit/e7a58231b5eab2057c9d78eb09760ce3c1da17a8))
* **zod:** write only the keys an XML Object has into .openapi() ([#442](https://github.com/otnc/hono-takibi/issues/442)) ([420b15b](https://github.com/otnc/hono-takibi/commit/420b15bb5abba8f67c65fab0dd1a1e1ba88fa08d))
* **zod:** write only the keys an XML Object has into .openapi() ([#442](https://github.com/otnc/hono-takibi/issues/442)) ([917334e](https://github.com/otnc/hono-takibi/commit/917334e43a503464ad79a0149c32479fed6bcf45))
* **zod:** write what `not` excludes from an int64 as bigint literals ([37d14c8](https://github.com/otnc/hono-takibi/commit/37d14c8ed693f7ef371b081a138b88b5029d016f))
* **zod:** write what `not` excludes from an int64 as bigint literals ([8d39608](https://github.com/otnc/hono-takibi/commit/8d39608d861dbb2b45d0e4e9633eff7750dd6142)), refs [#389](https://github.com/otnc/hono-takibi/issues/389)
* **zod:** x-error-message on a list of types is reported for a value that is of none of them ([#765](https://github.com/otnc/hono-takibi/issues/765)) ([106f5ef](https://github.com/otnc/hono-takibi/commit/106f5ef4c5ba7b6017d757e0b94c96538ebda9e2))
* **zod:** x-normalize is written for the four forms alone, so another value no longer answers 500 ([#766](https://github.com/otnc/hono-takibi/issues/766)) ([819dca5](https://github.com/otnc/hono-takibi/commit/819dca572bce16f20dc7869581917f1c4486f2a4))
* **zod:** x-properties-message is reported for a property that fails, not for a value that is no object ([#764](https://github.com/otnc/hono-takibi/issues/764)) ([ef47c30](https://github.com/otnc/hono-takibi/commit/ef47c309e8d845bc16ac8ef2641e66997f3fc219))


### Performance Improvements

* **cli:** keep the compiled modules between runs ([c94860b](https://github.com/otnc/hono-takibi/commit/c94860b887f7232139981a770c1dd5ecb4d51c73))
* **docs:** expand recursive schemas by structure, not by a budget of fifty ([93f8205](https://github.com/otnc/hono-takibi/commit/93f8205507e74e6b8f8c210e90a6e5419ba07b3d))
* read the parsed module by raw transfer, anchor every schema in one pass, and read a document without inline pointers as it is ([e67aa21](https://github.com/otnc/hono-takibi/commit/e67aa218c214d8a05bd64cb7d63b38c2599c80cd))
* **type:** name each component schema once instead of inlining every $ref ([b0c41dc](https://github.com/otnc/hono-takibi/commit/b0c41dcd3d653333b141369cbd2edb02662409e9))


### Reverts

* **openapi:** take the bundled document from swagger-parser as it is ([afc714f](https://github.com/otnc/hono-takibi/commit/afc714fe628ae5416734afa87c20150fb5ddd23c))

## [0.38.5](https://github.com/nakita628/hono-takibi/compare/v0.38.4...v0.38.5) (2026-12-31)


### Bug Fixes

* **mock:** honor array item restrictions and conditional lengths ([#799](https://github.com/nakita628/hono-takibi/issues/799)) ([8cae5e2](https://github.com/nakita628/hono-takibi/commit/8cae5e2cecabccfb933eed64b1a98e4384834b12))

## [0.38.4](https://github.com/nakita628/hono-takibi/compare/v0.38.3...v0.38.4) (2026-12-31)


### Bug Fixes

* **vite-plugin:** restore missing split files when the input is unchanged ([#800](https://github.com/nakita628/hono-takibi/issues/800)) ([ea71ddd](https://github.com/nakita628/hono-takibi/commit/ea71ddd808d9e0dd0a11ade239bb60bce99b4c50))

## [0.38.3](https://github.com/nakita628/hono-takibi/compare/v0.38.2...v0.38.3) (2026-12-31)


### Bug Fixes

* **mock:** honor minItems when array items are omitted or true ([#788](https://github.com/nakita628/hono-takibi/issues/788)) ([d6db7bb](https://github.com/nakita628/hono-takibi/commit/d6db7bb3840fc5b83332c7ef26084717b3354ca1))

## [0.38.2](https://github.com/nakita628/hono-takibi/compare/v0.38.1...v0.38.2) (2026-12-30)


### Bug Fixes

* **type:** group enum unions in allOf intersections ([#789](https://github.com/nakita628/hono-takibi/issues/789)) ([3ffb2af](https://github.com/nakita628/hono-takibi/commit/3ffb2afa6a29e1e34ec584c5bb4cb517be8f3872))

## [0.38.1](https://github.com/nakita628/hono-takibi/compare/v0.38.0...v0.38.1) (2026-12-30)


### Bug Fixes

* **hooks:** coalesce 204/205 query responses to null in TanStack Query hooks ([#778](https://github.com/nakita628/hono-takibi/issues/778)) ([33ac52c](https://github.com/nakita628/hono-takibi/commit/33ac52cae2672ca8dc625f44fdfe28e840871549))

## [0.38.0](https://github.com/nakita628/hono-takibi/compare/v0.37.0...v0.38.0) (2026-12-27)


### ⚠ BREAKING CHANGES

* **zod:** an int64 out of a JSON document is handed out as a number, so a response that has one is typed and `c.json()` takes it ([#769](https://github.com/nakita628/hono-takibi/issues/769))

### Bug Fixes

* **openapi:** an operation and a response keep their x-* extensions, so the served document has x-internal and x-codeSamples ([#768](https://github.com/nakita628/hono-takibi/issues/768)) ([72f1035](https://github.com/nakita628/hono-takibi/commit/72f10355a93d4e6521d33c60dff6c08a23b46807))
* **openapi:** the served document says type: integer for int32 and uint32, and keeps multipleOf and every format ([#763](https://github.com/nakita628/hono-takibi/issues/763)) ([29919b9](https://github.com/nakita628/hono-takibi/commit/29919b9468abc81e164cc1c20882c28630e2297a))
* **zod:** a pattern gets the `u` flag where it changes the match, so `𠮷` and an emoji count as one character ([#760](https://github.com/nakita628/hono-takibi/issues/760)) ([1408dac](https://github.com/nakita628/hono-takibi/commit/1408dacfded6efb3b4fed5c2dbe8403e58fd056f))
* **zod:** a pattern outside `type: string` is written as a regex literal, so `(?i)` no longer answers 500 ([#759](https://github.com/nakita628/hono-takibi/issues/759)) ([bacf2a3](https://github.com/nakita628/hono-takibi/commit/bacf2a35f40f6c8c73ba4f2eed669455e29dab9f))
* **zod:** an int64 out of a JSON document is handed out as a number, so a response that has one is typed and `c.json()` takes it ([#769](https://github.com/nakita628/hono-takibi/issues/769)) ([769bd9e](https://github.com/nakita628/hono-takibi/commit/769bd9e75c269a4dfc7b6a30049971dd792fa224))
* **zod:** const, enum and uniqueItems compare a value by its content, so the order of the keys no longer changes the answer ([#761](https://github.com/nakita628/hono-takibi/issues/761)) ([6100997](https://github.com/nakita628/hono-takibi/commit/61009979c012d37402a60116d0b5e2a8c65693f9))
* **zod:** x-error-message on a list of types is reported for a value that is of none of them ([#765](https://github.com/nakita628/hono-takibi/issues/765)) ([106f5ef](https://github.com/nakita628/hono-takibi/commit/106f5ef4c5ba7b6017d757e0b94c96538ebda9e2))
* **zod:** x-normalize is written for the four forms alone, so another value no longer answers 500 ([#766](https://github.com/nakita628/hono-takibi/issues/766)) ([819dca5](https://github.com/nakita628/hono-takibi/commit/819dca572bce16f20dc7869581917f1c4486f2a4))
* **zod:** x-properties-message is reported for a property that fails, not for a value that is no object ([#764](https://github.com/nakita628/hono-takibi/issues/764)) ([ef47c30](https://github.com/nakita628/hono-takibi/commit/ef47c309e8d845bc16ac8ef2641e66997f3fc219))

## [0.37.0](https://github.com/nakita628/hono-takibi/compare/v0.36.0...v0.37.0) (2026-12-21)


### Features

* **docs:** the docs are formatted with oxfmt, and `file` and a schema emitter module do one thing each ([#739](https://github.com/nakita628/hono-takibi/issues/739)) ([ae0379a](https://github.com/nakita628/hono-takibi/commit/ae0379a82b3a8f2a56b55ca0892b8ea4866f9892))

## [0.36.0](https://github.com/nakita628/hono-takibi/compare/v0.35.27...v0.36.0) (2026-12-14)


### ⚠ BREAKING CHANGES

* **config:** the `package` of an output says its package, and no `package.json` is looked for ([#734](https://github.com/nakita628/hono-takibi/issues/734))

### Features

* **config:** the `package` of an output says its package, and no `package.json` is looked for ([#734](https://github.com/nakita628/hono-takibi/issues/734)) ([5051718](https://github.com/nakita628/hono-takibi/commit/505171830b20dd97e3f65ee0ed0ff6306ae6b9de))

## [0.35.27](https://github.com/nakita628/hono-takibi/compare/v0.35.26...v0.35.27) (2026-12-13)


### Bug Fixes

* **type:** type a `$ref` into a component property as the routes declare it ([#729](https://github.com/nakita628/hono-takibi/issues/729)) ([12fa1f4](https://github.com/nakita628/hono-takibi/commit/12fa1f4f20edf45fe9389289adf99b6410e73ea3))

## [0.35.26](https://github.com/nakita628/hono-takibi/compare/v0.35.25...v0.35.26) (2026-12-08)


### Bug Fixes

* **client:** skip an `x-` extension of `paths`, and read a parameter `$ref` wherever it points ([#715](https://github.com/nakita628/hono-takibi/issues/715)) ([5579350](https://github.com/nakita628/hono-takibi/commit/557935048eb3f03eb8bcabe619450b54f1bdce75))
* **deps:** update dependency @effect/platform-node to v4.1.7 ([#703](https://github.com/nakita628/hono-takibi/issues/703)) ([5d44321](https://github.com/nakita628/hono-takibi/commit/5d44321ddfb019f66cd4164daf1bed787fd4d642))
* **deps:** update dependency effect to v4.1.7 ([#704](https://github.com/nakita628/hono-takibi/issues/704)) ([0a4dc81](https://github.com/nakita628/hono-takibi/commit/0a4dc810a784527830be9b3348da428f6c36ebbe))

## [0.35.25](https://github.com/nakita628/hono-takibi/compare/v0.35.24...v0.35.25) (2026-12-04)


### Bug Fixes

* **config:** accept a same-origin path such as `/api` as `client.baseUrl` ([#700](https://github.com/nakita628/hono-takibi/issues/700)) ([c753e89](https://github.com/nakita628/hono-takibi/commit/c753e8910f66d6fbd9a3886c5222796b86e6773e))

## [0.35.24](https://github.com/nakita628/hono-takibi/compare/v0.35.23...v0.35.24) (2026-11-30)


### Bug Fixes

* **lint:** make the leaf-module import rule fire ([#692](https://github.com/nakita628/hono-takibi/issues/692)) ([4695dae](https://github.com/nakita628/hono-takibi/commit/4695dae6631041d913cf95b37622c42750bdd082))
* **type:** write an optional property of a response without `| undefined` ([#695](https://github.com/nakita628/hono-takibi/issues/695)) ([bcd948b](https://github.com/nakita628/hono-takibi/commit/bcd948bab65f9da62a89e402565c54140a86afcd))

## [0.35.23](https://github.com/nakita628/hono-takibi/compare/v0.35.22...v0.35.23) (2026-11-30)


### Bug Fixes

* **hooks:** keep the method in the hook names of `GET /` ([#690](https://github.com/nakita628/hono-takibi/issues/690)) ([bcbaa2a](https://github.com/nakita628/hono-takibi/commit/bcbaa2a7e6125abedcc18eecedc8dbd2ad0bf417))

## [0.35.22](https://github.com/nakita628/hono-takibi/compare/v0.35.21...v0.35.22) (2026-11-30)


### Bug Fixes

* **hooks:** number an operation whose hook names an earlier operation declares ([#687](https://github.com/nakita628/hono-takibi/issues/687)) ([2dfc20b](https://github.com/nakita628/hono-takibi/commit/2dfc20b7fbdea88ab3373719445976b07ad2309b))

## [0.35.21](https://github.com/nakita628/hono-takibi/compare/v0.35.20...v0.35.21) (2026-11-30)


### Bug Fixes

* **openapi:** declare a path template parameter the document does not declare where the document is read ([#685](https://github.com/nakita628/hono-takibi/issues/685)) ([ee91760](https://github.com/nakita628/hono-takibi/commit/ee917605f0922360764cbc895855600aa801887f))

## [0.35.20](https://github.com/nakita628/hono-takibi/compare/v0.35.19...v0.35.20) (2026-11-30)


### Bug Fixes

* **openapi:** write out a path or webhook that is a `$ref` into `components.pathItems` where the document is read ([#682](https://github.com/nakita628/hono-takibi/issues/682)) ([a1092b9](https://github.com/nakita628/hono-takibi/commit/a1092b960b4957fb56eede97f3f5a47c5e100eed))

## [0.35.19](https://github.com/nakita628/hono-takibi/compare/v0.35.18...v0.35.19) (2026-11-30)


### Bug Fixes

* **zod:** write an int64 const / enum / default as the exact bigint, and a default on a `$ref` to an int64 as a bigint ([#680](https://github.com/nakita628/hono-takibi/issues/680)) ([e7a5823](https://github.com/nakita628/hono-takibi/commit/e7a58231b5eab2057c9d78eb09760ce3c1da17a8))

## [0.35.18](https://github.com/nakita628/hono-takibi/compare/v0.35.17...v0.35.18) (2026-11-30)


### Bug Fixes

* **zod:** ask the `not` beside `type: array` about the raw input ([#678](https://github.com/nakita628/hono-takibi/issues/678)) ([0e32ca1](https://github.com/nakita628/hono-takibi/commit/0e32ca1a2e745387547de724b149e73e7a94e993))

## [0.35.17](https://github.com/nakita628/hono-takibi/compare/v0.35.16...v0.35.17) (2026-11-30)


### Bug Fixes

* **zod:** keep `required` on an object beside `not`, and ask the `not` about the raw input ([#675](https://github.com/nakita628/hono-takibi/issues/675)) ([3786af5](https://github.com/nakita628/hono-takibi/commit/3786af5802309f9af343a27ef6a3010402a96292))

## [0.35.16](https://github.com/nakita628/hono-takibi/compare/v0.35.15...v0.35.16) (2026-11-30)


### Bug Fixes

* **mock:** check `Authorization` for every http scheme and openIdConnect ([#672](https://github.com/nakita628/hono-takibi/issues/672)) ([cad4206](https://github.com/nakita628/hono-takibi/commit/cad4206161bf51952af6cc73c42013ac07b10490))
* **zod:** let `dependentSchemas` and `if` / `then` / `else` see the keys the object does not declare ([#673](https://github.com/nakita628/hono-takibi/issues/673)) ([8bfbee2](https://github.com/nakita628/hono-takibi/commit/8bfbee29a2fd994d80f4a0f72eb163cd52c337f4))

## [0.35.15](https://github.com/nakita628/hono-takibi/compare/v0.35.14...v0.35.15) (2026-11-30)


### Bug Fixes

* **docs:** escape a pipe after a backslash, link brackets and scheme names in the aside ([#670](https://github.com/nakita628/hono-takibi/issues/670)) ([940a941](https://github.com/nakita628/hono-takibi/commit/940a941cb68082937967a5b6656157075dabf2f1))

## [0.35.14](https://github.com/nakita628/hono-takibi/compare/v0.35.13...v0.35.14) (2026-11-29)


### Bug Fixes

* **deps:** update dependency @effect/platform-node to v4.1.5 ([#659](https://github.com/nakita628/hono-takibi/issues/659)) ([cfb21d0](https://github.com/nakita628/hono-takibi/commit/cfb21d0d33510d34d21c95f48a378e127bcbb82b))
* **deps:** update dependency effect to v4.1.5 ([#660](https://github.com/nakita628/hono-takibi/issues/660)) ([dd363b9](https://github.com/nakita628/hono-takibi/commit/dd363b99cae477c17a33212d5f87f18c27cd38e1))

## [0.35.13](https://github.com/nakita628/hono-takibi/compare/v0.35.12...v0.35.13) (2026-11-25)


### Bug Fixes

* **zod:** parse arrow-function messages, await raw-input checks, keep the keywords still dropped beside a combinator, read boolean then / else ([#649](https://github.com/nakita628/hono-takibi/issues/649)) ([e8b9821](https://github.com/nakita628/hono-takibi/commit/e8b98214bea3d18bee6e8623c7a1708f1d022756))

## [0.35.12](https://github.com/nakita628/hono-takibi/compare/v0.35.11...v0.35.12) (2026-11-24)


### Bug Fixes

* **zod:** keep the keywords beside a combinator, call arrow-function messages, compare objects by value ([#643](https://github.com/nakita628/hono-takibi/issues/643)) ([c2fbdc0](https://github.com/nakita628/hono-takibi/commit/c2fbdc03a0d3673276dba81adbb711241e152c2d))

## [0.35.11](https://github.com/nakita628/hono-takibi/compare/v0.35.10...v0.35.11) (2026-11-24)


### Bug Fixes

* five generator bugs from the review ([#605](https://github.com/nakita628/hono-takibi/issues/605), [#606](https://github.com/nakita628/hono-takibi/issues/606), [#607](https://github.com/nakita628/hono-takibi/issues/607), [#610](https://github.com/nakita628/hono-takibi/issues/610), [#631](https://github.com/nakita628/hono-takibi/issues/631)) ([#641](https://github.com/nakita628/hono-takibi/issues/641)) ([5dfafff](https://github.com/nakita628/hono-takibi/commit/5dfafff2154feb426edfbb1c9e988a439c047c62))

## [0.35.10](https://github.com/nakita628/hono-takibi/compare/v0.35.9...v0.35.10) (2026-11-24)


### Bug Fixes

* **type:** write what the Zod schema outputs for allOf, any, patternProperties and untyped media types ([#639](https://github.com/nakita628/hono-takibi/issues/639)) ([354ea1e](https://github.com/nakita628/hono-takibi/commit/354ea1e0e578a65173e6556dc1814931af0d76f9))

## [0.35.9](https://github.com/nakita628/hono-takibi/compare/v0.35.8...v0.35.9) (2026-11-24)


### Bug Fixes

* accept a URL as the CLI input, encode x-dependentSchemas-message once, run the website e2e on package changes ([#637](https://github.com/nakita628/hono-takibi/issues/637)) ([f98c9a7](https://github.com/nakita628/hono-takibi/commit/f98c9a739db65d6755610caf43909ba53b88599b))

## [0.35.8](https://github.com/nakita628/hono-takibi/compare/v0.35.7...v0.35.8) (2026-11-24)


### Bug Fixes

* **template:** with split, read the group of a route from the handler file it lives in ([#628](https://github.com/nakita628/hono-takibi/issues/628)) ([dc8fd0d](https://github.com/nakita628/hono-takibi/commit/dc8fd0dd8a253d3b8bf3a8ee5a3dbe8c8972b4f9))
* **type:** write the type output with the writer the Zod output is typed with ([#630](https://github.com/nakita628/hono-takibi/issues/630)) ([111cfc0](https://github.com/nakita628/hono-takibi/commit/111cfc04a536f86c17143787aeed604b72a87662))

## [0.35.7](https://github.com/nakita628/hono-takibi/compare/v0.35.6...v0.35.7) (2026-11-24)


### Bug Fixes

* **shared:** compare resolved directories when a file is beside the client ([#626](https://github.com/nakita628/hono-takibi/issues/626)) ([7074048](https://github.com/nakita628/hono-takibi/commit/70740486f75cf483a5bd5288a2a5507e15b7784b))

## [0.35.6](https://github.com/nakita628/hono-takibi/compare/v0.35.5...v0.35.6) (2026-11-24)


### Bug Fixes

* **vite-plugin:** resolve from Vite's root, track the client output, watch .yml, generate on build ([#624](https://github.com/nakita628/hono-takibi/issues/624)) ([1a202f1](https://github.com/nakita628/hono-takibi/commit/1a202f157c05a92916768af558f09739556a9077))

## [0.35.5](https://github.com/nakita628/hono-takibi/compare/v0.35.4...v0.35.5) (2026-11-23)


### Bug Fixes

* four small generator bugs from the 0.35.3 review ([#595](https://github.com/nakita628/hono-takibi/issues/595), [#599](https://github.com/nakita628/hono-takibi/issues/599), [#602](https://github.com/nakita628/hono-takibi/issues/602), [#603](https://github.com/nakita628/hono-takibi/issues/603)) ([#620](https://github.com/nakita628/hono-takibi/issues/620)) ([6c2d9c9](https://github.com/nakita628/hono-takibi/commit/6c2d9c95b15cb074d3d94ef6e6071b6e20bdb98a))

## [0.35.4](https://github.com/nakita628/hono-takibi/compare/v0.35.3...v0.35.4) (2026-11-23)


### Bug Fixes

* **hooks:** number a prefix key getter whose name is taken ([#536](https://github.com/nakita628/hono-takibi/issues/536)) ([#561](https://github.com/nakita628/hono-takibi/issues/561)) ([62f67d2](https://github.com/nakita628/hono-takibi/commit/62f67d2ea5c05ddccf8324b9139d88665cb4f461))

## [0.35.3](https://github.com/nakita628/hono-takibi/compare/v0.35.2...v0.35.3) (2026-11-23)


### Bug Fixes

* **template:** leave operations without responses out of index.ts ([#545](https://github.com/nakita628/hono-takibi/issues/545)) ([#559](https://github.com/nakita628/hono-takibi/issues/559)) ([b3dd1eb](https://github.com/nakita628/hono-takibi/commit/b3dd1eb193b1ac5b56e5290a7729920af571de5e))

## [0.35.2](https://github.com/nakita628/hono-takibi/compare/v0.35.1...v0.35.2) (2026-11-23)


### Bug Fixes

* **template:** write the segment index to __index.ts, not over the barrel index.ts ([#557](https://github.com/nakita628/hono-takibi/issues/557)) ([dbadbd9](https://github.com/nakita628/hono-takibi/commit/dbadbd925cbf46cb69fcee9e015d722ffa408406))

## [0.35.1](https://github.com/nakita628/hono-takibi/compare/v0.35.0...v0.35.1) (2026-11-23)


### Bug Fixes

* **hooks:** escape a path that contains ' in the query keys ([#553](https://github.com/nakita628/hono-takibi/issues/553)) ([05c192c](https://github.com/nakita628/hono-takibi/commit/05c192c965c9d4cd6f9cd6a9446b22cc84951588))

## [0.35.0](https://github.com/nakita628/hono-takibi/compare/v0.34.0...v0.35.0) (2026-11-23)


### ⚠ BREAKING CHANGES

* **hooks:** generate angular-query hooks for @tanstack/angular-query ([#551](https://github.com/nakita628/hono-takibi/issues/551))

### Features

* **hooks:** generate angular-query hooks for @tanstack/angular-query ([#551](https://github.com/nakita628/hono-takibi/issues/551)) ([09bdfa5](https://github.com/nakita628/hono-takibi/commit/09bdfa5fe4d4e817bd0f355a12b97ea6c914e411))

## [0.34.0](https://github.com/nakita628/hono-takibi/compare/v0.33.7...v0.34.0) (2026-11-23)


### Features

* **template:** with a # pathAlias, write fully specified imports so the output runs on Node ([#549](https://github.com/nakita628/hono-takibi/issues/549)) ([1927c3e](https://github.com/nakita628/hono-takibi/commit/1927c3ed9447e40762ffdb829e478da5d8396c75))

## [0.33.7](https://github.com/nakita628/hono-takibi/compare/v0.33.6...v0.33.7) (2026-11-23)


### Bug Fixes

* **zod:** declare a schema pointed at inside a component schema as a component ([#538](https://github.com/nakita628/hono-takibi/issues/538)) ([c1ce9a3](https://github.com/nakita628/hono-takibi/commit/c1ce9a39af2939765cfa997feae24750fdc242f8))

## [0.33.6](https://github.com/nakita628/hono-takibi/compare/v0.33.5...v0.33.6) (2026-11-23)


### Bug Fixes

* **zod:** read a pointer through a $ref on its way ([#537](https://github.com/nakita628/hono-takibi/issues/537)) ([74340da](https://github.com/nakita628/hono-takibi/commit/74340da081b780bd73df54e03064c47d67bd1b77))

## [0.33.5](https://github.com/nakita628/hono-takibi/compare/v0.33.4...v0.33.5) (2026-11-23)


### Bug Fixes

* **zod:** do not write a sibling oneOf / anyOf, not or patternProperties into the document when it copies too much out of the components ([#533](https://github.com/nakita628/hono-takibi/issues/533)) ([e031e45](https://github.com/nakita628/hono-takibi/commit/e031e456b483d71abb488679b48c4d6e9a62cdbf))
* **zod:** resolve a $ref that points inside a component schema to the schema it names ([#535](https://github.com/nakita628/hono-takibi/issues/535)) ([a3b83a2](https://github.com/nakita628/hono-takibi/commit/a3b83a2d15370544c0fd66a36293c3923d17d1bc))

## [0.33.4](https://github.com/nakita628/hono-takibi/compare/v0.33.3...v0.33.4) (2026-11-23)


### Bug Fixes

* **type:** apply the null of a nullable allOf member to the whole intersection ([#529](https://github.com/nakita628/hono-takibi/issues/529)) ([ad4f053](https://github.com/nakita628/hono-takibi/commit/ad4f053b2038eae271896d885415a9737cd69c13))

## [0.33.3](https://github.com/nakita628/hono-takibi/compare/v0.33.2...v0.33.3) (2026-11-23)


### Bug Fixes

* type output keys, enums and status codes, schema-less response content, api export, digit-led handler names, long handler chains, repeated sibling references ([#525](https://github.com/nakita628/hono-takibi/issues/525)) ([c6b3125](https://github.com/nakita628/hono-takibi/commit/c6b3125dc0d6f1e4759cf3282814a4cdeb538019))

## [0.33.2](https://github.com/nakita628/hono-takibi/compare/v0.33.1...v0.33.2) (2026-11-23)


### Bug Fixes

* type-check contentSchema strings, in-segment path parameters, and GET hooks named like library imports ([#523](https://github.com/nakita628/hono-takibi/issues/523)) ([d3de6d1](https://github.com/nakita628/hono-takibi/commit/d3de6d1ccd0400400a8f327ebefb28548afca942))

## [0.33.1](https://github.com/nakita628/hono-takibi/compare/v0.33.0...v0.33.1) (2026-11-22)


### Bug Fixes

* **routes:** declare the path parameters a template names and the document leaves out ([#514](https://github.com/nakita628/hono-takibi/issues/514)) ([9bb41e4](https://github.com/nakita628/hono-takibi/commit/9bb41e4b70565567aa40ac2a5131de2ec43e1a66))

## [0.33.0](https://github.com/nakita628/hono-takibi/compare/v0.32.7...v0.33.0) (2026-11-22)


### Features

* **template:** name handler files in kebab case, by the first path segment ([#512](https://github.com/nakita628/hono-takibi/issues/512)) ([db5ec8f](https://github.com/nakita628/hono-takibi/commit/db5ec8f3070624f17d18f5e82ee311e09c5ea08a))

## [0.32.7](https://github.com/nakita628/hono-takibi/compare/v0.32.6...v0.32.7) (2026-11-22)


### Bug Fixes

* **zod:** apply a declared type beside allOf / anyOf / oneOf ([#495](https://github.com/nakita628/hono-takibi/issues/495)) ([29a1684](https://github.com/nakita628/hono-takibi/commit/29a1684a240bf0b0e8e04439b01f2683bbd6ccea))
* **zod:** apply sibling combinators and strict allOf members, and keep schemas in the document ([#496](https://github.com/nakita628/hono-takibi/issues/496)) ([a7330a8](https://github.com/nakita628/hono-takibi/commit/a7330a88bca0db3d43bcddca813284f499af17ba))

## [0.32.6](https://github.com/nakita628/hono-takibi/compare/v0.32.5...v0.32.6) (2026-11-22)


### Bug Fixes

* **deps:** update dependency oxfmt to ^0.78.0 ([2e0a777](https://github.com/nakita628/hono-takibi/commit/2e0a77721feedfdf6295905d2288a140dd0a36bc))
* **deps:** update dependency oxfmt to ^0.78.0 ([cbd224f](https://github.com/nakita628/hono-takibi/commit/cbd224f755d4874e85fe5595b947b4600cf23059))
* **zod:** address review round 2 — type-aware lint and knip hints ([#471](https://github.com/nakita628/hono-takibi/issues/471)) ([a90ed11](https://github.com/nakita628/hono-takibi/commit/a90ed112019235347437348aa8db30943d602576))
* **zod:** distribute sibling shape into nullable/defaulted branches ([#471](https://github.com/nakita628/hono-takibi/issues/471)) ([c6aead2](https://github.com/nakita628/hono-takibi/commit/c6aead2b0f2d623ae5830924523c2e773fa01610))
* **zod:** drop the success-gate parse in the unevaluatedProperties check ([#480](https://github.com/nakita628/hono-takibi/issues/480)) ([d6a9c73](https://github.com/nakita628/hono-takibi/commit/d6a9c7367f7efb6558096511457f1af2e8a84e6d))
* **zod:** keep check-pipe for x-catch branches; distribute allOf $ref nullable members ([#471](https://github.com/nakita628/hono-takibi/issues/471)) ([ed6757b](https://github.com/nakita628/hono-takibi/commit/ed6757bd4e6bf5d6baf9fd1ba76e2fb4f39b753c))
