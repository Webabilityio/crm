# Changelog

## [1.17.0](https://github.com/Webabilityio/crm/compare/v1.16.0...v1.17.0) (2026-12-09)


### Features

* add reviewed MCP integrations ([#245](https://github.com/Webabilityio/crm/issues/245)) ([ce278b0](https://github.com/Webabilityio/crm/commit/ce278b08a145394c8d6af0af910ba0edfd35fc44))
* **agent:** apply sourced facts to empty fields automatically ([#112](https://github.com/Webabilityio/crm/issues/112)) ([0342c8e](https://github.com/Webabilityio/crm/commit/0342c8ee62561c8df1db16644c2b049617c908a0))
* **agent:** bound agent builder retries and improve chat scrolling ([#89](https://github.com/Webabilityio/crm/issues/89)) ([7780f81](https://github.com/Webabilityio/crm/commit/7780f81a219813fcf54e6b5dd612a7d40e31d32b))
* **agent:** CMP-1 add sandboxed builder and runner runtimes ([#60](https://github.com/Webabilityio/crm/issues/60)) ([d033dbf](https://github.com/Webabilityio/crm/commit/d033dbf0a0bc966499454a402219b65130b6397a))
* **agent:** document agent — Questback-brand SOW + generic doc builder, DocuSign draft-first, CONTRACT_SENT SOW task ([e710430](https://github.com/Webabilityio/crm/commit/e7104300acce5f940b90acb8b35c7d904a90d79f))
* **agent:** keep a schedule on local time and chosen weekdays ([0838d6d](https://github.com/Webabilityio/crm/commit/0838d6d1f3d5c13f030da2cbe6cec1f9428f3bf9))
* **agent:** list open tasks across a run's approved scope ([f96c3ba](https://github.com/Webabilityio/crm/commit/f96c3ba715f05b32cf7d75bbd656f3df02c01915))
* **agent:** per-record state so runs only read what is new, changed, or due ([79aa9e3](https://github.com/Webabilityio/crm/commit/79aa9e396baf824e40d4a895366bad8f6fd2412a))
* **agent:** per-record state so runs only read what is new, changed, or due ([67a29ef](https://github.com/Webabilityio/crm/commit/67a29efec8893477010704a04538d1cbbf0ccd74))
* **agent:** read people from Context.dev instead of RapidAPI (CMP-86) ([#158](https://github.com/Webabilityio/crm/issues/158)) ([7b9288b](https://github.com/Webabilityio/crm/commit/7b9288b024f870fe5cb48b642255ebca645c261b))
* **agent:** run every agent step on Morph Ultra when MORPH_API_KEY is set ([f3afb5c](https://github.com/Webabilityio/crm/commit/f3afb5c5bb91bd6a084d0d2780dedf030c6d2b58))
* **agent:** run every agent step on Morph Ultra when MORPH_API_KEY is set ([1536a6d](https://github.com/Webabilityio/crm/commit/1536a6da055cadc65fe3de8dff7f2e26c4165e1a))
* **agent:** scope field backfill tasks to records missing values ([#163](https://github.com/Webabilityio/crm/issues/163)) ([3be7bbd](https://github.com/Webabilityio/crm/commit/3be7bbd69fe8b814ee2599a29b33e73f02a66245))
* **agent:** set_field_value writes a deal's native amount, currency and expected close date ([37e94f3](https://github.com/Webabilityio/crm/commit/37e94f30a458d399bf6c0df52443fd4fd7737180))
* **agent:** stop suggesting a URL that already matches the field ([#120](https://github.com/Webabilityio/crm/issues/120)) ([ed43055](https://github.com/Webabilityio/crm/commit/ed43055be2885a2de29f16374b07b3e077cace22))
* **api:** add microsoft sign-in and outlook mailbox sync ([#73](https://github.com/Webabilityio/crm/issues/73)) ([2a0062f](https://github.com/Webabilityio/crm/commit/2a0062fb76ffdaa5bbbb3848a5573b8b53cd0036))
* **api:** backfill a lost Gmail window without live-mail side effects ([2d2fdcd](https://github.com/Webabilityio/crm/commit/2d2fdcd5df184d5ec0356f984aab0ce4bc46b7bc))
* **api:** enhance email domain handling with machine address detection ([70d7e84](https://github.com/Webabilityio/crm/commit/70d7e84b6532a45fae8cdf98e73aa3f19ff39fbb))
* **api:** enhance onboarding and research key handling ([f1d1332](https://github.com/Webabilityio/crm/commit/f1d133213042573672fc0a1d819290221eb686a1))
* **api:** implement Context.dev key verification and enhance capabil… ([d42a04e](https://github.com/Webabilityio/crm/commit/d42a04ec0d2a3d1d35839e8958ad01e12e8f0de0))
* **api:** implement Context.dev key verification and enhance capabilities handling ([5ca4eae](https://github.com/Webabilityio/crm/commit/5ca4eae9871615bfbffededaceeca2a9e4598348))
* **api:** implement delete functionality for companies, contacts, an… ([96bf31b](https://github.com/Webabilityio/crm/commit/96bf31b72d0c8d8931d124e8670e2fc02601f830))
* **api:** implement delete functionality for companies, contacts, and deals ([4457f73](https://github.com/Webabilityio/crm/commit/4457f7348a222ef32d34dedb74c75202c50a01a1))
* **app:** add dashboard and overview components for enhanced user experience ([181bd28](https://github.com/Webabilityio/crm/commit/181bd28b016c1abacaeec3cf3581e76011af6152))
* **app:** adopt Neo design system and EvilCharts ([#262](https://github.com/Webabilityio/crm/issues/262)) ([ee56599](https://github.com/Webabilityio/crm/commit/ee56599a09f2425e82e185da8d49bf1d8ab7386d))
* **app:** CMP-12 review agent drafts before deployment ([#63](https://github.com/Webabilityio/crm/issues/63)) ([51a4a11](https://github.com/Webabilityio/crm/commit/51a4a118432863980c88dc0f7c0d9e56aa4462ae))
* **app:** CMP-46 add the private agent builder workspace ([#62](https://github.com/Webabilityio/crm/issues/62)) ([f64c88f](https://github.com/Webabilityio/crm/commit/f64c88fe9d3e1a72e67e630f01817f75cfddaedd))
* **app:** CMP-47 add inline composer context ([57336ab](https://github.com/Webabilityio/crm/commit/57336abc2cc5d599aa1467bae0345482ac3de1d5))
* **app:** copy the tracking snippet for the selected install method ([#128](https://github.com/Webabilityio/crm/issues/128)) ([30e0137](https://github.com/Webabilityio/crm/commit/30e01377781559375c3a58ada50b63016dea7d57))
* **app:** search company dropdowns instead of scrolling them ([#125](https://github.com/Webabilityio/crm/issues/125)) ([3b558a8](https://github.com/Webabilityio/crm/commit/3b558a82155d556aa4ff2860121ddf314e2ae88c))
* **brand-mapping:** introduce fillable function and enhance brand update logic ([aad5945](https://github.com/Webabilityio/crm/commit/aad59457baca4d99fcb0e693e86623c593fccae7))
* **calendar:** a screen for every contractual clock ([ee26e49](https://github.com/Webabilityio/crm/commit/ee26e499c56d1fdc1e320662e453ef7469d527e6))
* **company:** a lifecycle field, because the CRM could not say who its customers are ([4479216](https://github.com/Webabilityio/crm/commit/4479216d4c96569032aef31813b2eee2c470815e))
* csv company import ([#253](https://github.com/Webabilityio/crm/issues/253)) ([81afb5f](https://github.com/Webabilityio/crm/commit/81afb5fe7f6ef8c43a1d0c70284e14bdae88b395))
* **db:** add peek script for inspecting database contents ([#110](https://github.com/Webabilityio/crm/issues/110)) ([acae8ec](https://github.com/Webabilityio/crm/commit/acae8ec1ab29851ec66a8a1e8e89672bef6e7eca))
* **db:** CMP-1 persist durable custom agents ([#67](https://github.com/Webabilityio/crm/issues/67)) ([4e79f83](https://github.com/Webabilityio/crm/commit/4e79f837dba6654806a1d3f99632ec34343a2b6d))
* **db:** record where an obligation came from, on Activity ([6430e37](https://github.com/Webabilityio/crm/commit/6430e37ce585de07053f1b80ac80d8620bc0ff5f))
* **deals:** winning a deal now spawns its contractual obligations ([ffcc25a](https://github.com/Webabilityio/crm/commit/ffcc25a4c5809932b183167433f884e2d8c35188))
* **document-agent:** SOW builder options added while producing the Zonar SOW ([c902231](https://github.com/Webabilityio/crm/commit/c9022318d01f59dbadd43de840ccdfdd57b17eff))
* edit a deployed agent, and show what Slack actually granted (CMP-77) ([#109](https://github.com/Webabilityio/crm/issues/109)) ([76b443a](https://github.com/Webabilityio/crm/commit/76b443ae4fe2567c5c5e51465a82db5faa1f3e62))
* **email:** queue and send outbound email via Brevo ([6ae4bf7](https://github.com/Webabilityio/crm/commit/6ae4bf7c09f9bdbe3dc5bc356e2babf1c4cba410))
* enrichment queue widget (CMP-92) ([#159](https://github.com/Webabilityio/crm/issues/159)) ([5e11482](https://github.com/Webabilityio/crm/commit/5e11482bee237d94a6eca8dfecbe6e7850df9c7a))
* **landing:** enhance agent section and footer for improved layout and user engagement ([ad4ceaa](https://github.com/Webabilityio/crm/commit/ad4ceaa9abec8eb5a829a2c6d8553614441e3519))
* **mailbox:** read what an email says, not just that it arrived ([ee2aefc](https://github.com/Webabilityio/crm/commit/ee2aefcb2721517b2334f5d647eb1170c02e9664))
* **obligations:** a morning alarm, not a daily digest ([ab2822d](https://github.com/Webabilityio/crm/commit/ab2822db7a0430bdbb365f1c21e16c0677a60207))
* **obligations:** closing a re-check now spawns the next one ([292244c](https://github.com/Webabilityio/crm/commit/292244ca40f1f10bf08ed4ce2c3d6747a744974a))
* **obligations:** expose the compliance calendar over tRPC ([95a3a11](https://github.com/Webabilityio/crm/commit/95a3a11f514e3cf6794c77ce39a78e59484dec91))
* **obligations:** give the alarm a caller ([0198cec](https://github.com/Webabilityio/crm/commit/0198cec25df6dbed1a95a282df7725b73abfa50a))
* **obligations:** stable obligationKey + partial unique index ([39fe196](https://github.com/Webabilityio/crm/commit/39fe196dbcd17aea3e12b85c3c6945a1ca7cc133))
* **obligations:** the audit clock starts when the customer responds ([a1e4c50](https://github.com/Webabilityio/crm/commit/a1e4c50c066b6396e164724284680d64e5a12a33))
* **obligations:** the commitment ledger — what we owe, the day we win ([5c8d044](https://github.com/Webabilityio/crm/commit/5c8d044b5be7ad653345a39efe5fc00127ca633a))
* **obligations:** the dated clocks this business actually runs on ([ec36a38](https://github.com/Webabilityio/crm/commit/ec36a38bfec99450c2ecdedb087df2a787eb4072))
* **ops:** Crons & Syncs settings page — every scheduled dependency, with derived health ([d10d6f1](https://github.com/Webabilityio/crm/commit/d10d6f152af94a1116861672354e64af59736242))
* page the enrichment queue (CMP-92) ([#160](https://github.com/Webabilityio/crm/issues/160)) ([8c1abb1](https://github.com/Webabilityio/crm/commit/8c1abb14f4a60e0f9232914958869acccd610f71))
* **proxy:** implement marketing flag for landing page visibility ([81a36d6](https://github.com/Webabilityio/crm/commit/81a36d66da79564a01a68af43c8639bfd676bdfd))
* rebuild tasks page ([#257](https://github.com/Webabilityio/crm/issues/257)) ([711c909](https://github.com/Webabilityio/crm/commit/711c909cf016e738c5b2e9418310485ad67bee47))
* **seo-audit:** add SEO audit skill and related resources ([f266040](https://github.com/Webabilityio/crm/commit/f266040348e91c689170be5d459fe8a9dbf5df64))
* **templates:** the reseller agreement that never existed ([a3384de](https://github.com/Webabilityio/crm/commit/a3384decd576ae37a2bbd90b004d94ecdff4fdea))
* **tracking:** add website tracking with form capture and attribution ([e050ff9](https://github.com/Webabilityio/crm/commit/e050ff9cd62897880da6cceebe765d51aef8f723))
* **tracking:** support installing the tracking tag via Google Tag Manager ([#124](https://github.com/Webabilityio/crm/issues/124)) ([2d8129c](https://github.com/Webabilityio/crm/commit/2d8129ccdd75ca2630289f4bf0cacd04505150b3))
* **trials:** define trial engagement on scans, not widget impressions ([0fa6029](https://github.com/Webabilityio/crm/commit/0fa602964ebce2c830da7e16c15fe20e9a512ca7))
* **turbo:** update test dependencies and document workspace behavior ([6d2e6e4](https://github.com/Webabilityio/crm/commit/6d2e6e445c0618fb73f30f161767f52b647064b3))


### Fixes

* **agent:** add just-bash so eve 0.69 can build without Docker ([04f9453](https://github.com/Webabilityio/crm/commit/04f945389641da7e4575c650ce2e574abf5260d9))
* **agent:** build document PDFs on the agent host and copy them into the sandbox ([857f75a](https://github.com/Webabilityio/crm/commit/857f75ab182f53437873e84feb39e69da188dd72))
* **agent:** declare granted write actions in draft access summary ([#93](https://github.com/Webabilityio/crm/issues/93)) ([ad4f9f3](https://github.com/Webabilityio/crm/commit/ad4f9f31c81fd6bdad89abb6adb5a208d51c19ed))
* **agent:** default model to deepseek/deepseek-v4-flash ([0e76d1d](https://github.com/Webabilityio/crm/commit/0e76d1d980b1673de8b9e051f72b1815faf896e6))
* **agent:** fill blank fields on the dispatch tick instead of sign-in ([#117](https://github.com/Webabilityio/crm/issues/117)) ([9660952](https://github.com/Webabilityio/crm/commit/96609529f9f7be27441a88267a05e9a6c8f9c23c))
* **agent:** let the assistant chat read the deal list it is told to use (CMP-77) ([#139](https://github.com/Webabilityio/crm/issues/139)) ([e86a0fb](https://github.com/Webabilityio/crm/commit/e86a0fbe4076ec3ead43f9ab24c3ac805070819a))
* **agent:** make scheduled runs report no action needed instead of failing ([2930e18](https://github.com/Webabilityio/crm/commit/2930e186ae783f311a96808565808cee57e2c086))
* **agent:** pick Morph when each step starts, not at build time ([#7](https://github.com/Webabilityio/crm/issues/7)) ([5c03b8d](https://github.com/Webabilityio/crm/commit/5c03b8d9c97851d487c276511bf999e18eb92e3d))
* **agent:** raise per-session output cap to 150K ([f4370e9](https://github.com/Webabilityio/crm/commit/f4370e9b84afecaedb38dae555261440c2fe7e83))
* **agent:** raise per-session output cap to 150K ([c89da22](https://github.com/Webabilityio/crm/commit/c89da2258c5e00cc1eb776f21392b651a0054b8f))
* **agent:** set_record_state must return plain JSON; do not re-list due records mid-run ([e2fd7fe](https://github.com/Webabilityio/crm/commit/e2fd7fe4c53ffe3900d4780c8880ff1c42c0031c))
* **agent:** set_record_state returns plain JSON; no mid-run re-listing ([fcd2fb7](https://github.com/Webabilityio/crm/commit/fcd2fb7c85bc7cb0dfe9438dfbbe9146fc279b5c))
* **agent:** settle staged runs when the session parks ([073fb72](https://github.com/Webabilityio/crm/commit/073fb72d0a98ebe8c443c578b7bf41e05cb51476))
* **agent:** stop declaring an event nobody reads (lint:slop) ([#10](https://github.com/Webabilityio/crm/issues/10)) ([6d01ff3](https://github.com/Webabilityio/crm/commit/6d01ff394e269614dc818ff74f0a353554701302))
* **agent:** stop scheduled runs dying on the session input-token cap ([1271a13](https://github.com/Webabilityio/crm/commit/1271a13eb396dfc9ace679bb866e6354b9c74832))
* **agent:** stop scheduled runs dying on the session input-token cap ([ce64c54](https://github.com/Webabilityio/crm/commit/ce64c545ee430c574baad6f3c61190278fe72bc3))
* **api:** add one-click local session login ([#249](https://github.com/Webabilityio/crm/issues/249)) ([5699b1c](https://github.com/Webabilityio/crm/commit/5699b1c80baed0d9440fe0563c94fcf4604a4d2a))
* **api:** dev-session --print mints a session without the local login link ([151c6c7](https://github.com/Webabilityio/crm/commit/151c6c7cf83f96feed895023d394d3a65b34d69a))
* **api:** restart a mailbox sync after its account is reconnected ([9fadb7d](https://github.com/Webabilityio/crm/commit/9fadb7dcf407057ddaba95f20a5afa94c11f3018))
* **api:** serve openapi.json and bundle swagger deps in function build ([#166](https://github.com/Webabilityio/crm/issues/166)) ([7ea4f37](https://github.com/Webabilityio/crm/commit/7ea4f37cd65e93d62d3977e08a0df476b3aa4479))
* **api:** warn when the deployed schema does not match schema.prisma ([#88](https://github.com/Webabilityio/crm/issues/88)) ([f445c68](https://github.com/Webabilityio/crm/commit/f445c68a815ad1635498591daa494d18d9508ccf))
* **app:** CMP-47 consolidate agent builder presentation ([#64](https://github.com/Webabilityio/crm/issues/64)) ([1809d27](https://github.com/Webabilityio/crm/commit/1809d277c31f64b2ea3dd44615175b47bcbbda34))
* **app:** generate route types before type checking ([03d4069](https://github.com/Webabilityio/crm/commit/03d406976cc0a15601b53516a3041c27606489ed))
* **app:** inherit build environment variables ([#251](https://github.com/Webabilityio/crm/issues/251)) ([0f0b928](https://github.com/Webabilityio/crm/commit/0f0b92842b94a7d8a7a18649621da96f42de480a))
* **app:** move chat beneath overview in icon rail ([#83](https://github.com/Webabilityio/crm/issues/83)) ([b63497d](https://github.com/Webabilityio/crm/commit/b63497d07c5c33d119b9d759c81341e422afd8cd))
* **app:** prevent url param collision between fields sheet and table filter ([#175](https://github.com/Webabilityio/crm/issues/175)) ([1cebe1e](https://github.com/Webabilityio/crm/commit/1cebe1e5b3087007c4eac8b18add38ff9e8dd69b))
* **app:** render agent transcript chronologically with anchored tool results ([#92](https://github.com/Webabilityio/crm/issues/92)) ([0e68e45](https://github.com/Webabilityio/crm/commit/0e68e45909182c875ea58ba18fb89d9a87032e11))
* **app:** show select field values in record tables ([#133](https://github.com/Webabilityio/crm/issues/133)) ([1d89b43](https://github.com/Webabilityio/crm/commit/1d89b43e2d0ad376970be09f9446f1903203ec09))
* **auth:** clear host-only session cookies on sign-out ([928ea5c](https://github.com/Webabilityio/crm/commit/928ea5c97ec9f8ee1a50bcca84c96677678687b1))
* **auth:** clear host-only session cookies on sign-out ([0ea5cca](https://github.com/Webabilityio/crm/commit/0ea5cca74607cadb9c3e024a710ea1308a5b5bd0))
* **auth:** force Google consent so every sign-in yields a refresh token ([2b3ea31](https://github.com/Webabilityio/crm/commit/2b3ea31f6608ac76d1d9f62507e7da21899b2ea2))
* **auth:** only pin Google's hd when exactly one domain is allowed ([43f076c](https://github.com/Webabilityio/crm/commit/43f076c84452b88485b3b9dd2783ea378dd35cb4))
* **auth:** separate Google chooser hints from access ([#252](https://github.com/Webabilityio/crm/issues/252)) ([2bd8282](https://github.com/Webabilityio/crm/commit/2bd82826019d3b534c9454a2a993875404c600c0))
* **calendar:** rows now open the deal and can be marked done ([fd6bf8c](https://github.com/Webabilityio/crm/commit/fd6bf8cd8c0c3d96cfb91e02c4f254bd71555a53))
* **ci:** fall back to the pushed commit when release-please reports no sha ([d1efd97](https://github.com/Webabilityio/crm/commit/d1efd9730570730fc569d124f2c74559d47fe790))
* **ci:** make a release one pull request instead of two ([206c746](https://github.com/Webabilityio/crm/commit/206c7461e75ee4827960ec07a02843d107514f20))
* **ci:** make the release guard reject only genuinely untagged pull requests ([#105](https://github.com/Webabilityio/crm/issues/105)) ([815a832](https://github.com/Webabilityio/crm/commit/815a832fbefe4c96ad15cee1679be116e590e132))
* **ci:** ship releases by opening a pull request into release ([#114](https://github.com/Webabilityio/crm/issues/114)) ([924060b](https://github.com/Webabilityio/crm/commit/924060bac114d7fba6681c6b1b2f38de19f36440))
* **ci:** stop the auto-titler downgrading a release ([8a1e390](https://github.com/Webabilityio/crm/commit/8a1e3901ec5e6eeca13b0b0af4c3edbc0e57736d))
* **ci:** tag releases automatically and keep previews off the production schema ([#82](https://github.com/Webabilityio/crm/issues/82)) ([6078a84](https://github.com/Webabilityio/crm/commit/6078a84b4fa435914f77601dc2c6e67c28de4bc3))
* **deals:** a deal won BEFORE this feature can still be told what it was ([1daf5d6](https://github.com/Webabilityio/crm/commit/1daf5d6cfc2e35dcb34661bccf0f498b071259b6))
* **deals:** a won deal only spawns audit obligations if it IS an audit ([47a1146](https://github.com/Webabilityio/crm/commit/47a11466d0d440c98ccefe21dcf96b1d7a62de04))
* **deals:** restating the engagement type reconciles the clocks ([416bba6](https://github.com/Webabilityio/crm/commit/416bba6165cddc3087874c46290f9010e36ed46f))
* **deals:** the UI can answer the question winning a deal now asks ([b17c87b](https://github.com/Webabilityio/crm/commit/b17c87bfef30ff2651a7d0eabeb2d2113603c164))
* **deps:** bump @hono/node-server to 2.1.3 (GHSA-rmxm-3fg6-px4f) ([51e6b24](https://github.com/Webabilityio/crm/commit/51e6b248c78ce076fff47361d3f685caa2fd0c7f))
* **docker:** bake the real API origin into the app's client bundle ([ee9c07a](https://github.com/Webabilityio/crm/commit/ee9c07af17f58a152488010db8ebbb93c051a68f))
* **docker:** install curl so Coolify's healthcheck can run ([d8fb528](https://github.com/Webabilityio/crm/commit/d8fb5289ad9aa5123c3b247757671effe2143326))
* **mailbox:** skip a thread whose every participant is one of ours (DEV-1592) ([#9](https://github.com/Webabilityio/crm/issues/9)) ([c426851](https://github.com/Webabilityio/crm/commit/c426851f66e4e4330279697c5a707336852e25b4))
* name the assistant WebAbility instead of Comp AI in Slack and agent copy ([844d135](https://github.com/Webabilityio/crm/commit/844d1357803faed180ce0c5c2cbc5e1424d3c6c1))
* **obligations:** alarm on runway per kind, and rank what lapses first ([81e1cfd](https://github.com/Webabilityio/crm/commit/81e1cfd4a0775e81938a0d31cd4d8d3a812f202c))
* **obligations:** only OPEN clocks match, and a moved date updates the clock ([3eae2e7](https://github.com/Webabilityio/crm/commit/3eae2e7635072eaa88822348891161ff616cb29f))
* **obligations:** scope idempotency to the account, and put kind in the key ([da125c7](https://github.com/Webabilityio/crm/commit/da125c7f6682643177bcb37242412d1d872c65db))
* **obligations:** the alarm was blind to every hand-typed task ([60346b9](https://github.com/Webabilityio/crm/commit/60346b9a7555763eed79a848430aec91e3e59bbd))
* **ops:** wrap external-cron purpose cells instead of colliding ([b90ca76](https://github.com/Webabilityio/crm/commit/b90ca7689297394aef77544a16d76b0dbea1e546))
* preserve durable builder input requests ([#255](https://github.com/Webabilityio/crm/issues/255)) ([84812f9](https://github.com/Webabilityio/crm/commit/84812f96e4f4618d337871c051411da8e24d1df8))
* **proxy:** refine redirect logic for sign-in path ([73875f0](https://github.com/Webabilityio/crm/commit/73875f0cc22852a035a4f832beb3ced6d111decd))
* **proxy:** update redirect logic for signed-out users ([8871e49](https://github.com/Webabilityio/crm/commit/8871e49d153db694933537a6ac28219d7761478b))
* stop a finished enrichment reading as failed ([#173](https://github.com/Webabilityio/crm/issues/173)) ([2946580](https://github.com/Webabilityio/crm/commit/2946580afdd43419ce08165a0d55ba9d084c554e))
* **ui:** complete token field states ([#256](https://github.com/Webabilityio/crm/issues/256)) ([50f53bc](https://github.com/Webabilityio/crm/commit/50f53bcb74b883ac38ef3eeda0362bd0495f4026))
* **ui:** show the WebAbility logo and name in the app shell instead of the Comp AI wordmark ([cb989d7](https://github.com/Webabilityio/crm/commit/cb989d72f0f340cb7f969e3260687fac01c686e0))
* unblock the test suite and actually install the git hooks (CMP-83) ([#152](https://github.com/Webabilityio/crm/issues/152)) ([652135b](https://github.com/Webabilityio/crm/commit/652135be27e9c3e22c06e4d6cfb47746f5c6c9c1))
* update vulnerable dependencies ([#250](https://github.com/Webabilityio/crm/issues/250)) ([70914bf](https://github.com/Webabilityio/crm/commit/70914bfe5322a449a3f14bcd0015a3247b7c478a))
* update vulnerable dependencies and checks ([#243](https://github.com/Webabilityio/crm/issues/243)) ([09df0ed](https://github.com/Webabilityio/crm/commit/09df0ed5ea1bf8e14df4cb7a0416d8c4a87a9336))


### Refactors

* **api:** enhance deletion logic and activity stamp handling ([68f6014](https://github.com/Webabilityio/crm/commit/68f6014eeb68b3fe863fd81e7cb266e2a309d4d0))
* **api:** improve email normalization and enhance record deletion handling ([277afef](https://github.com/Webabilityio/crm/commit/277afef311bd0aa3f48443046052d588c912d673))
* **api:** update record deletion tests and enhance agent task handling ([82694a6](https://github.com/Webabilityio/crm/commit/82694a6c4a3b9774e672207e9ca9f413c96dd9fe))
* **app:** CMP-59 harden CRM UI foundations ([#61](https://github.com/Webabilityio/crm/issues/61)) ([d8123e6](https://github.com/Webabilityio/crm/commit/d8123e6dd6a02986d0a9211c68dfaa110cdc0901))
* clear anti-slop type assertions and conditional object spreads (CMP-81) ([#146](https://github.com/Webabilityio/crm/issues/146)) ([bfd4dad](https://github.com/Webabilityio/crm/commit/bfd4dadfd1df44566676902a2477bfa112ca1413))
* **landing:** remove unused Link imports from agent and capabili… ([e2a5a7f](https://github.com/Webabilityio/crm/commit/e2a5a7fc8dd42bdb210e4b1ea851ebde46195392))
* **landing:** remove unused Link imports from agent and capabilities sections ([66213dd](https://github.com/Webabilityio/crm/commit/66213dd2dec88954a831771ccb087f78ce7d7e20))
* **landing:** replace Link components with divs for improved layout consistency ([79749f5](https://github.com/Webabilityio/crm/commit/79749f5e0f760a7d8ceacac6a02e5c30e1d9d2e1))
* parse every remaining I/O boundary into a domain type (CMP-82) ([#151](https://github.com/Webabilityio/crm/issues/151)) ([3fb9922](https://github.com/Webabilityio/crm/commit/3fb9922b63aae5e97518d6712037e70b21899a76))
* **proxy:** streamline onboarding and research gate handling ([a189eab](https://github.com/Webabilityio/crm/commit/a189eab99a74e574ca95df8648d58c9109bad0e1))
* **proxy:** streamline onboarding and research gate handling ([14cb932](https://github.com/Webabilityio/crm/commit/14cb93285600164f61834126098ad7d507141f82))


### Documentation

* **api:** explain runtime openapi document and vendoring rules ([#170](https://github.com/Webabilityio/crm/issues/170)) ([630f2c9](https://github.com/Webabilityio/crm/commit/630f2c9f375b5ae084ed708d21bcdb563c774a4f))
* bound agent knowledge retrieval ([#254](https://github.com/Webabilityio/crm/issues/254)) ([9cf3997](https://github.com/Webabilityio/crm/commit/9cf3997403b77223b1c6b9df81f2031124d3ab20))
* **deploy:** record the domains actually in use, and the Cloudflare traps ([9bb3fa4](https://github.com/Webabilityio/crm/commit/9bb3fa4712e2386abfeb136e19f2c1b63365b71e))
* **env:** document landing page behavior based on IS_MARKETING flag ([bde4fd5](https://github.com/Webabilityio/crm/commit/bde4fd55aeb848f3fb7b4ee207f12c5bf37c7866))
* **env:** update .env.example and api.md to clarify marketing flag usage ([34900ae](https://github.com/Webabilityio/crm/commit/34900ae78faa490f0bbe6fc8d9a2fc742f7dd959))
* propose an i18n layer ([#143](https://github.com/Webabilityio/crm/issues/143)) ([64440c6](https://github.com/Webabilityio/crm/commit/64440c6827394af69659a1d0205574a6726868a8))
* **README:** add stars badge for project visibility ([4dd7e90](https://github.com/Webabilityio/crm/commit/4dd7e90632d98911c5a4531848ef6bdf9626eb19))
* **README:** align images for better presentation in the README ([a075794](https://github.com/Webabilityio/crm/commit/a075794975b2beef2cdab16cf11e38b5d0bd3423))
* **README:** remove duplicate stars badge and improve project visibility ([96173a1](https://github.com/Webabilityio/crm/commit/96173a1ebb6f37167cac443a4f508ef7f15433cb))
* **README:** update stars badge positioning for improved visibility ([b48268e](https://github.com/Webabilityio/crm/commit/b48268e18cf93686006a7d57ee31918fb41c8ecb))
* remove median task workflow and document branching from main ([#196](https://github.com/Webabilityio/crm/issues/196)) ([f655085](https://github.com/Webabilityio/crm/commit/f6550854d6311487d670d6ee1708f6e3ce7d6884))

## [1.16.0](https://github.com/trycompai/crm/compare/v1.15.3...v1.16.0) (2026-10-22)


### Features

* add reviewed MCP integrations ([#245](https://github.com/trycompai/crm/issues/245)) ([ce278b0](https://github.com/trycompai/crm/commit/ce278b08a145394c8d6af0af910ba0edfd35fc44))


### Fixes

* update vulnerable dependencies and checks ([#243](https://github.com/trycompai/crm/issues/243)) ([09df0ed](https://github.com/trycompai/crm/commit/09df0ed5ea1bf8e14df4cb7a0416d8c4a87a9336))


### Documentation

* remove median task workflow and document branching from main ([#196](https://github.com/trycompai/crm/issues/196)) ([f655085](https://github.com/trycompai/crm/commit/f6550854d6311487d670d6ee1708f6e3ce7d6884))

## [1.15.3](https://github.com/trycompai/crm/compare/v1.15.2...v1.15.3) (2026-08-21)


### Fixes

* **app:** prevent url param collision between fields sheet and table filter ([#175](https://github.com/trycompai/crm/issues/175)) ([1cebe1e](https://github.com/trycompai/crm/commit/1cebe1e5b3087007c4eac8b18add38ff9e8dd69b))
* stop a finished enrichment reading as failed ([#173](https://github.com/trycompai/crm/issues/173)) ([2946580](https://github.com/trycompai/crm/commit/2946580afdd43419ce08165a0d55ba9d084c554e))

## [1.15.2](https://github.com/trycompai/crm/compare/v1.15.1...v1.15.2) (2026-08-20)


### Documentation

* **api:** explain runtime openapi document and vendoring rules ([#170](https://github.com/trycompai/crm/issues/170)) ([630f2c9](https://github.com/trycompai/crm/commit/630f2c9f375b5ae084ed708d21bcdb563c774a4f))

## [1.15.1](https://github.com/trycompai/crm/compare/v1.15.0...v1.15.1) (2026-08-20)


### Fixes

* **api:** serve openapi.json and bundle swagger deps in function build ([#166](https://github.com/trycompai/crm/issues/166)) ([7ea4f37](https://github.com/trycompai/crm/commit/7ea4f37cd65e93d62d3977e08a0df476b3aa4479))

## [1.15.0](https://github.com/trycompai/crm/compare/v1.14.0...v1.15.0) (2026-08-20)


### Features

* **agent:** scope field backfill tasks to records missing values ([#163](https://github.com/trycompai/crm/issues/163)) ([3be7bbd](https://github.com/trycompai/crm/commit/3be7bbd69fe8b814ee2599a29b33e73f02a66245))

## [1.14.0](https://github.com/trycompai/crm/compare/v1.13.0...v1.14.0) (2026-08-18)


### Features

* **agent:** read people from Context.dev instead of RapidAPI (CMP-86) ([#158](https://github.com/trycompai/crm/issues/158)) ([7b9288b](https://github.com/trycompai/crm/commit/7b9288b024f870fe5cb48b642255ebca645c261b))
* enrichment queue widget (CMP-92) ([#159](https://github.com/trycompai/crm/issues/159)) ([5e11482](https://github.com/trycompai/crm/commit/5e11482bee237d94a6eca8dfecbe6e7850df9c7a))
* page the enrichment queue (CMP-92) ([#160](https://github.com/trycompai/crm/issues/160)) ([8c1abb1](https://github.com/trycompai/crm/commit/8c1abb14f4a60e0f9232914958869acccd610f71))


### Fixes

* unblock the test suite and actually install the git hooks (CMP-83) ([#152](https://github.com/trycompai/crm/issues/152)) ([652135b](https://github.com/trycompai/crm/commit/652135be27e9c3e22c06e4d6cfb47746f5c6c9c1))


### Refactors

* clear anti-slop type assertions and conditional object spreads (CMP-81) ([#146](https://github.com/trycompai/crm/issues/146)) ([bfd4dad](https://github.com/trycompai/crm/commit/bfd4dadfd1df44566676902a2477bfa112ca1413))
* parse every remaining I/O boundary into a domain type (CMP-82) ([#151](https://github.com/trycompai/crm/issues/151)) ([3fb9922](https://github.com/trycompai/crm/commit/3fb9922b63aae5e97518d6712037e70b21899a76))


### Documentation

* propose an i18n layer ([#143](https://github.com/trycompai/crm/issues/143)) ([64440c6](https://github.com/trycompai/crm/commit/64440c6827394af69659a1d0205574a6726868a8))

## [1.13.0](https://github.com/trycompai/crm/compare/v1.12.0...v1.13.0) (2026-08-12)


### Features

* **app:** search company dropdowns instead of scrolling them ([#125](https://github.com/trycompai/crm/issues/125)) ([3b558a8](https://github.com/trycompai/crm/commit/3b558a82155d556aa4ff2860121ddf314e2ae88c))


### Fixes

* **agent:** let the assistant chat read the deal list it is told to use (CMP-77) ([#139](https://github.com/trycompai/crm/issues/139)) ([e86a0fb](https://github.com/trycompai/crm/commit/e86a0fbe4076ec3ead43f9ab24c3ac805070819a))
* **app:** show select field values in record tables ([#133](https://github.com/trycompai/crm/issues/133)) ([1d89b43](https://github.com/trycompai/crm/commit/1d89b43e2d0ad376970be09f9446f1903203ec09))

## [1.12.0](https://github.com/trycompai/crm/compare/v1.11.0...v1.12.0) (2026-08-11)


### Features

* edit a deployed agent, and show what Slack actually granted (CMP-77) ([#109](https://github.com/trycompai/crm/issues/109)) ([76b443a](https://github.com/trycompai/crm/commit/76b443ae4fe2567c5c5e51465a82db5faa1f3e62))

## [1.11.0](https://github.com/trycompai/crm/compare/v1.10.0...v1.11.0) (2026-08-11)


### Features

* **app:** copy the tracking snippet for the selected install method ([#128](https://github.com/trycompai/crm/issues/128)) ([30e0137](https://github.com/trycompai/crm/commit/30e01377781559375c3a58ada50b63016dea7d57))

## [1.10.0](https://github.com/trycompai/crm/compare/v1.9.0...v1.10.0) (2026-08-11)


### Features

* **tracking:** support installing the tracking tag via Google Tag Manager ([#124](https://github.com/trycompai/crm/issues/124)) ([2d8129c](https://github.com/trycompai/crm/commit/2d8129ccdd75ca2630289f4bf0cacd04505150b3))

## [1.9.0](https://github.com/trycompai/crm/compare/v1.8.2...v1.9.0) (2026-08-11)


### Features

* **agent:** stop suggesting a URL that already matches the field ([#120](https://github.com/trycompai/crm/issues/120)) ([ed43055](https://github.com/trycompai/crm/commit/ed43055be2885a2de29f16374b07b3e077cace22))

## [1.8.2](https://github.com/trycompai/crm/compare/v1.8.1...v1.8.2) (2026-08-11)


### Fixes

* **agent:** fill blank fields on the dispatch tick instead of sign-in ([#117](https://github.com/trycompai/crm/issues/117)) ([9660952](https://github.com/trycompai/crm/commit/96609529f9f7be27441a88267a05e9a6c8f9c23c))

## [1.8.1](https://github.com/trycompai/crm/compare/v1.8.0...v1.8.1) (2026-08-11)


### Fixes

* **ci:** ship releases by opening a pull request into release ([#114](https://github.com/trycompai/crm/issues/114)) ([924060b](https://github.com/trycompai/crm/commit/924060bac114d7fba6681c6b1b2f38de19f36440))

## [1.8.0](https://github.com/trycompai/crm/compare/v1.7.0...v1.8.0) (2026-08-11)


### Features

* **agent:** apply sourced facts to empty fields automatically ([#112](https://github.com/trycompai/crm/issues/112)) ([0342c8e](https://github.com/trycompai/crm/commit/0342c8ee62561c8df1db16644c2b049617c908a0))

## [1.7.0](https://github.com/trycompai/crm/compare/v1.6.1...v1.7.0) (2026-08-11)


### Features

* **db:** add peek script for inspecting database contents ([#110](https://github.com/trycompai/crm/issues/110)) ([acae8ec](https://github.com/trycompai/crm/commit/acae8ec1ab29851ec66a8a1e8e89672bef6e7eca))

## [1.6.1](https://github.com/trycompai/crm/compare/v1.6.0...v1.6.1) (2026-08-11)


### Fixes

* **ci:** fall back to the pushed commit when release-please reports no sha ([d1efd97](https://github.com/trycompai/crm/commit/d1efd9730570730fc569d124f2c74559d47fe790))
* **ci:** make a release one pull request instead of two ([206c746](https://github.com/trycompai/crm/commit/206c7461e75ee4827960ec07a02843d107514f20))

## [1.6.0](https://github.com/trycompai/crm/compare/v1.5.1...v1.6.0) (2026-08-11)


### Features

* **tracking:** add website tracking with form capture and attribution ([e050ff9](https://github.com/trycompai/crm/commit/e050ff9cd62897880da6cceebe765d51aef8f723))


### Fixes

* **ci:** make the release guard reject only genuinely untagged pull requests ([#105](https://github.com/trycompai/crm/issues/105)) ([815a832](https://github.com/trycompai/crm/commit/815a832fbefe4c96ad15cee1679be116e590e132))
* **ci:** stop the auto-titler downgrading a release ([8a1e390](https://github.com/trycompai/crm/commit/8a1e3901ec5e6eeca13b0b0af4c3edbc0e57736d))

## [1.5.1](https://github.com/trycompai/crm/compare/v1.5.0...v1.5.1) (2026-08-08)


### Fixes

* **api:** warn when the deployed schema does not match schema.prisma ([#88](https://github.com/trycompai/crm/issues/88)) ([f445c68](https://github.com/trycompai/crm/commit/f445c68a815ad1635498591daa494d18d9508ccf))

## [1.5.0](https://github.com/trycompai/crm/compare/v1.4.0...v1.5.0) (2026-08-08)


### Features

* **agent:** bound agent builder retries and improve chat scrolling ([#89](https://github.com/trycompai/crm/issues/89)) ([7780f81](https://github.com/trycompai/crm/commit/7780f81a219813fcf54e6b5dd612a7d40e31d32b))


### Fixes

* **agent:** declare granted write actions in draft access summary ([#93](https://github.com/trycompai/crm/issues/93)) ([ad4f9f3](https://github.com/trycompai/crm/commit/ad4f9f31c81fd6bdad89abb6adb5a208d51c19ed))
* **app:** render agent transcript chronologically with anchored tool results ([#92](https://github.com/trycompai/crm/issues/92)) ([0e68e45](https://github.com/trycompai/crm/commit/0e68e45909182c875ea58ba18fb89d9a87032e11))

## [1.4.0](https://github.com/trycompai/crm/compare/v1.3.0...v1.4.0) (2026-08-07)


### Features

* **agent:** CMP-1 add sandboxed builder and runner runtimes ([#60](https://github.com/trycompai/crm/issues/60)) ([d033dbf](https://github.com/trycompai/crm/commit/d033dbf0a0bc966499454a402219b65130b6397a))
* **app:** CMP-12 review agent drafts before deployment ([#63](https://github.com/trycompai/crm/issues/63)) ([51a4a11](https://github.com/trycompai/crm/commit/51a4a118432863980c88dc0f7c0d9e56aa4462ae))
* **app:** CMP-46 add the private agent builder workspace ([#62](https://github.com/trycompai/crm/issues/62)) ([f64c88f](https://github.com/trycompai/crm/commit/f64c88fe9d3e1a72e67e630f01817f75cfddaedd))
* **app:** CMP-47 add inline composer context ([57336ab](https://github.com/trycompai/crm/commit/57336abc2cc5d599aa1467bae0345482ac3de1d5))
* **db:** CMP-1 persist durable custom agents ([#67](https://github.com/trycompai/crm/issues/67)) ([4e79f83](https://github.com/trycompai/crm/commit/4e79f837dba6654806a1d3f99632ec34343a2b6d))


### Fixes

* **app:** CMP-47 consolidate agent builder presentation ([#64](https://github.com/trycompai/crm/issues/64)) ([1809d27](https://github.com/trycompai/crm/commit/1809d277c31f64b2ea3dd44615175b47bcbbda34))
* **app:** move chat beneath overview in icon rail ([#83](https://github.com/trycompai/crm/issues/83)) ([b63497d](https://github.com/trycompai/crm/commit/b63497d07c5c33d119b9d759c81341e422afd8cd))
* **ci:** tag releases automatically and keep previews off the production schema ([#82](https://github.com/trycompai/crm/issues/82)) ([6078a84](https://github.com/trycompai/crm/commit/6078a84b4fa435914f77601dc2c6e67c28de4bc3))


### Refactors

* **app:** CMP-59 harden CRM UI foundations ([#61](https://github.com/trycompai/crm/issues/61)) ([d8123e6](https://github.com/trycompai/crm/commit/d8123e6dd6a02986d0a9211c68dfaa110cdc0901))

## [1.3.0](https://github.com/trycompai/crm/compare/v1.2.0...v1.3.0) (2026-08-07)


### Features

* **api:** add microsoft sign-in and outlook mailbox sync ([#73](https://github.com/trycompai/crm/issues/73)) ([2a0062f](https://github.com/trycompai/crm/commit/2a0062fb76ffdaa5bbbb3848a5573b8b53cd0036))
* **api:** enhance email domain handling with machine address detection ([70d7e84](https://github.com/trycompai/crm/commit/70d7e84b6532a45fae8cdf98e73aa3f19ff39fbb))
* **api:** enhance onboarding and research key handling ([f1d1332](https://github.com/trycompai/crm/commit/f1d133213042573672fc0a1d819290221eb686a1))
* **api:** implement Context.dev key verification and enhance capabil… ([d42a04e](https://github.com/trycompai/crm/commit/d42a04ec0d2a3d1d35839e8958ad01e12e8f0de0))
* **api:** implement Context.dev key verification and enhance capabilities handling ([5ca4eae](https://github.com/trycompai/crm/commit/5ca4eae9871615bfbffededaceeca2a9e4598348))
* **api:** implement delete functionality for companies, contacts, an… ([96bf31b](https://github.com/trycompai/crm/commit/96bf31b72d0c8d8931d124e8670e2fc02601f830))
* **api:** implement delete functionality for companies, contacts, and deals ([4457f73](https://github.com/trycompai/crm/commit/4457f7348a222ef32d34dedb74c75202c50a01a1))
* **app:** add dashboard and overview components for enhanced user experience ([181bd28](https://github.com/trycompai/crm/commit/181bd28b016c1abacaeec3cf3581e76011af6152))
* **brand-mapping:** introduce fillable function and enhance brand update logic ([aad5945](https://github.com/trycompai/crm/commit/aad59457baca4d99fcb0e693e86623c593fccae7))
* **landing:** enhance agent section and footer for improved layout and user engagement ([ad4ceaa](https://github.com/trycompai/crm/commit/ad4ceaa9abec8eb5a829a2c6d8553614441e3519))
* **proxy:** implement marketing flag for landing page visibility ([81a36d6](https://github.com/trycompai/crm/commit/81a36d66da79564a01a68af43c8639bfd676bdfd))
* **seo-audit:** add SEO audit skill and related resources ([f266040](https://github.com/trycompai/crm/commit/f266040348e91c689170be5d459fe8a9dbf5df64))
* **turbo:** update test dependencies and document workspace behavior ([6d2e6e4](https://github.com/trycompai/crm/commit/6d2e6e445c0618fb73f30f161767f52b647064b3))


### Fixes

* **app:** generate route types before type checking ([03d4069](https://github.com/trycompai/crm/commit/03d406976cc0a15601b53516a3041c27606489ed))
* **proxy:** refine redirect logic for sign-in path ([73875f0](https://github.com/trycompai/crm/commit/73875f0cc22852a035a4f832beb3ced6d111decd))
* **proxy:** update redirect logic for signed-out users ([8871e49](https://github.com/trycompai/crm/commit/8871e49d153db694933537a6ac28219d7761478b))


### Refactors

* **api:** enhance deletion logic and activity stamp handling ([68f6014](https://github.com/trycompai/crm/commit/68f6014eeb68b3fe863fd81e7cb266e2a309d4d0))
* **api:** improve email normalization and enhance record deletion handling ([277afef](https://github.com/trycompai/crm/commit/277afef311bd0aa3f48443046052d588c912d673))
* **api:** update record deletion tests and enhance agent task handling ([82694a6](https://github.com/trycompai/crm/commit/82694a6c4a3b9774e672207e9ca9f413c96dd9fe))
* **landing:** remove unused Link imports from agent and capabili… ([e2a5a7f](https://github.com/trycompai/crm/commit/e2a5a7fc8dd42bdb210e4b1ea851ebde46195392))
* **landing:** remove unused Link imports from agent and capabilities sections ([66213dd](https://github.com/trycompai/crm/commit/66213dd2dec88954a831771ccb087f78ce7d7e20))
* **landing:** replace Link components with divs for improved layout consistency ([79749f5](https://github.com/trycompai/crm/commit/79749f5e0f760a7d8ceacac6a02e5c30e1d9d2e1))
* **proxy:** streamline onboarding and research gate handling ([a189eab](https://github.com/trycompai/crm/commit/a189eab99a74e574ca95df8648d58c9109bad0e1))
* **proxy:** streamline onboarding and research gate handling ([14cb932](https://github.com/trycompai/crm/commit/14cb93285600164f61834126098ad7d507141f82))


### Documentation

* **env:** document landing page behavior based on IS_MARKETING flag ([bde4fd5](https://github.com/trycompai/crm/commit/bde4fd55aeb848f3fb7b4ee207f12c5bf37c7866))
* **env:** update .env.example and api.md to clarify marketing flag usage ([34900ae](https://github.com/trycompai/crm/commit/34900ae78faa490f0bbe6fc8d9a2fc742f7dd959))
* **README:** add stars badge for project visibility ([4dd7e90](https://github.com/trycompai/crm/commit/4dd7e90632d98911c5a4531848ef6bdf9626eb19))
* **README:** align images for better presentation in the README ([a075794](https://github.com/trycompai/crm/commit/a075794975b2beef2cdab16cf11e38b5d0bd3423))
* **README:** remove duplicate stars badge and improve project visibility ([96173a1](https://github.com/trycompai/crm/commit/96173a1ebb6f37167cac443a4f508ef7f15433cb))
* **README:** update stars badge positioning for improved visibility ([b48268e](https://github.com/trycompai/crm/commit/b48268e18cf93686006a7d57ee31918fb41c8ecb))

## [1.2.0](https://github.com/trycompai/crm/compare/v1.1.0...v1.2.0) (2026-08-07)


### Features

* **api:** add microsoft sign-in and outlook mailbox sync ([#73](https://github.com/trycompai/crm/issues/73)) ([2a0062f](https://github.com/trycompai/crm/commit/2a0062fb76ffdaa5bbbb3848a5573b8b53cd0036))

## [1.1.0](https://github.com/trycompai/crm/compare/v1.0.0...v1.1.0) (2026-08-06)


### Features

* **api:** enhance email domain handling with machine address detection ([70d7e84](https://github.com/trycompai/crm/commit/70d7e84b6532a45fae8cdf98e73aa3f19ff39fbb))
* **api:** enhance onboarding and research key handling ([f1d1332](https://github.com/trycompai/crm/commit/f1d133213042573672fc0a1d819290221eb686a1))
* **api:** implement Context.dev key verification and enhance capabil… ([d42a04e](https://github.com/trycompai/crm/commit/d42a04ec0d2a3d1d35839e8958ad01e12e8f0de0))
* **api:** implement Context.dev key verification and enhance capabilities handling ([5ca4eae](https://github.com/trycompai/crm/commit/5ca4eae9871615bfbffededaceeca2a9e4598348))
* **api:** implement delete functionality for companies, contacts, an… ([96bf31b](https://github.com/trycompai/crm/commit/96bf31b72d0c8d8931d124e8670e2fc02601f830))
* **api:** implement delete functionality for companies, contacts, and deals ([4457f73](https://github.com/trycompai/crm/commit/4457f7348a222ef32d34dedb74c75202c50a01a1))
* **app:** add dashboard and overview components for enhanced user experience ([181bd28](https://github.com/trycompai/crm/commit/181bd28b016c1abacaeec3cf3581e76011af6152))
* **landing:** enhance agent section and footer for improved layout and user engagement ([ad4ceaa](https://github.com/trycompai/crm/commit/ad4ceaa9abec8eb5a829a2c6d8553614441e3519))
* **proxy:** implement marketing flag for landing page visibility ([81a36d6](https://github.com/trycompai/crm/commit/81a36d66da79564a01a68af43c8639bfd676bdfd))
* **seo-audit:** add SEO audit skill and related resources ([f266040](https://github.com/trycompai/crm/commit/f266040348e91c689170be5d459fe8a9dbf5df64))
* **turbo:** update test dependencies and document workspace behavior ([6d2e6e4](https://github.com/trycompai/crm/commit/6d2e6e445c0618fb73f30f161767f52b647064b3))


### Fixes

* **app:** generate route types before type checking ([03d4069](https://github.com/trycompai/crm/commit/03d406976cc0a15601b53516a3041c27606489ed))
* **proxy:** refine redirect logic for sign-in path ([73875f0](https://github.com/trycompai/crm/commit/73875f0cc22852a035a4f832beb3ced6d111decd))
* **proxy:** update redirect logic for signed-out users ([8871e49](https://github.com/trycompai/crm/commit/8871e49d153db694933537a6ac28219d7761478b))


### Refactors

* **api:** enhance deletion logic and activity stamp handling ([68f6014](https://github.com/trycompai/crm/commit/68f6014eeb68b3fe863fd81e7cb266e2a309d4d0))
* **api:** improve email normalization and enhance record deletion handling ([277afef](https://github.com/trycompai/crm/commit/277afef311bd0aa3f48443046052d588c912d673))
* **api:** update record deletion tests and enhance agent task handling ([82694a6](https://github.com/trycompai/crm/commit/82694a6c4a3b9774e672207e9ca9f413c96dd9fe))
* **landing:** remove unused Link imports from agent and capabili… ([e2a5a7f](https://github.com/trycompai/crm/commit/e2a5a7fc8dd42bdb210e4b1ea851ebde46195392))
* **landing:** remove unused Link imports from agent and capabilities sections ([66213dd](https://github.com/trycompai/crm/commit/66213dd2dec88954a831771ccb087f78ce7d7e20))
* **landing:** replace Link components with divs for improved layout consistency ([79749f5](https://github.com/trycompai/crm/commit/79749f5e0f760a7d8ceacac6a02e5c30e1d9d2e1))
* **proxy:** streamline onboarding and research gate handling ([a189eab](https://github.com/trycompai/crm/commit/a189eab99a74e574ca95df8648d58c9109bad0e1))
* **proxy:** streamline onboarding and research gate handling ([14cb932](https://github.com/trycompai/crm/commit/14cb93285600164f61834126098ad7d507141f82))


### Documentation

* **env:** document landing page behavior based on IS_MARKETING flag ([bde4fd5](https://github.com/trycompai/crm/commit/bde4fd55aeb848f3fb7b4ee207f12c5bf37c7866))
* **env:** update .env.example and api.md to clarify marketing flag usage ([34900ae](https://github.com/trycompai/crm/commit/34900ae78faa490f0bbe6fc8d9a2fc742f7dd959))
* **README:** add stars badge for project visibility ([4dd7e90](https://github.com/trycompai/crm/commit/4dd7e90632d98911c5a4531848ef6bdf9626eb19))
* **README:** align images for better presentation in the README ([a075794](https://github.com/trycompai/crm/commit/a075794975b2beef2cdab16cf11e38b5d0bd3423))
* **README:** remove duplicate stars badge and improve project visibility ([96173a1](https://github.com/trycompai/crm/commit/96173a1ebb6f37167cac443a4f508ef7f15433cb))
* **README:** update stars badge positioning for improved visibility ([b48268e](https://github.com/trycompai/crm/commit/b48268e18cf93686006a7d57ee31918fb41c8ecb))

## 1.0.0 (2026-08-03)


### Features

* **brand-mapping:** introduce fillable function and enhance brand update logic ([aad5945](https://github.com/trycompai/crm/commit/aad59457baca4d99fcb0e693e86623c593fccae7))
