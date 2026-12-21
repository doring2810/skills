# Coupang Product Tester Review

English | [한국어](README.ko.md)

## What this skill is for

Write honest Korean reviews for products received free through the Coupang product tester program (쿠팡체험단). The skill turns product details and your own experience notes into a review title, body, photo captions, and a suggested star rating. It puts a clear sponsorship disclosure on the first line, as the Korea Fair Trade Commission's endorsement guidelines require, and it never invents experiences or hides drawbacks. Gaps are marked `[확인 필요]` for you to fill in. No scripts or packages are required, and the skill does not sign in to Coupang or post reviews.

See [SKILL.md](SKILL.md) for the authoritative workflow and [the disclosure notes](references/disclosure.md) for the sources behind the disclosure wording.

## Install with GitHub Copilot CLI

With GitHub Copilot CLI installed, run these commands in your terminal:

```sh
copilot plugin marketplace add doring2810/skills
copilot plugin install coupang-review@justinyoo-skills
```

If you already registered the marketplace, skip the first command. If you installed the complete collection, this skill is already included.

For other agents, installation methods, and local checkouts, see the [Skills installation guide](../../docs/skills-installation-guide.md).

## Usage

In a GitHub Copilot CLI session, try:

```text
/coupang-review 상품: 무선 핸디 청소기(화이트). 원룸, 고양이 1마리, 2주 동안 매일 10분 사용. 흡입력은 고양이 털까지 잘 빨아들임. 소음이 커서 밤에는 못 씀. 완충 3시간, 한 번 충전으로 원룸 두 번 청소. 사진: 언박싱, 바닥 청소, 먼지통.
```
