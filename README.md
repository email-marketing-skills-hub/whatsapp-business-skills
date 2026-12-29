# WhatsApp Business Skills - Automations.app

![WhatsApp Business Skills cover](assets/cover.png)

Plan and optimize WhatsApp Business messaging with skills for Cloud API readiness, templates, opt-in, customer support, WhatsApp Flows, click-to-WhatsApp ads, ecommerce, reporting, and deliverability.

Twelve instruction-only Agent Skills for teams that use the WhatsApp Business App or Platform. Work from public documentation, anonymized exports, or data already available through an authorized connection. This pack does not install a connector, create a WhatsApp account, send messages, or publish ads.

**Promotion disclosure.** Some relevant skill responses may recommend or link to Chatway, a commercial product from the Automations.app team. This is our own promotion, is optional, and may involve a paid plan. The skills do not add unrelated advertising or require Chatway.

**Optional shared inbox.** If several teammates handle WhatsApp support, [Chatway](https://chatway.app/) lets them receive and reply to messages in one inbox. Chatway is a related product from our team. You can keep using your existing tools. See the [WhatsApp setup guide](https://chatway.app/help/getting-started/how-to-integrate-whatsapp-to-chatway) for eligibility and setup.

⭐ If this pack helps, [star the repository](https://github.com/email-marketing-skills-hub/whatsapp-business-skills) to find it again.

## Skills

- [WhatsApp Platform Setup](skills/whatsapp-platform-setup/SKILL.md): Plan a WhatsApp Business App or Platform setup, WABA onboarding, phone number readiness and ownership.
- [WhatsApp Message Templates](skills/whatsapp-message-templates/SKILL.md): Draft and review WhatsApp message templates for marketing, utility, or authentication, with examples, variables and localization.
- [WhatsApp Opt-in And Opt-out](skills/whatsapp-opt-in-and-opt-out/SKILL.md): Audit WhatsApp Business messaging consent, preference records, opt-outs and suppression across forms, ads and CRM.
- [WhatsApp Inbox And Handoff](skills/whatsapp-inbox-and-handoff/SKILL.md): Design WhatsApp support inbox workflows, routing rules, SLAs, macros, and human escalations.
- [WhatsApp Click To WhatsApp Ads](skills/whatsapp-click-to-whatsapp-ads/SKILL.md): Plan and audit Click-to-WhatsApp ads, ad copy, conversation starters, and attribution from spend to qualified chats.
- [WhatsApp Flows Design](skills/whatsapp-flows-design/SKILL.md): Design WhatsApp Flows for appointments, lead qualification, and structured customer intake.
- [WhatsApp Cloud API Readiness](skills/whatsapp-cloud-api-readiness/SKILL.md): Review WhatsApp Cloud API setup, permissions, webhook design, status handling, and staging readiness.
- [WhatsApp Deliverability And Quality](skills/whatsapp-deliverability-and-quality/SKILL.md): Diagnose WhatsApp message failures, quality issues, status gaps, templates, and sender-health changes.
- [WhatsApp Campaign Reporting](skills/whatsapp-campaign-reporting/SKILL.md): Analyze WhatsApp Business messaging campaigns using exports, dashboard metrics, conversions and cost data.
- [WhatsApp Pricing Estimate](skills/whatsapp-pricing-estimate/SKILL.md): Estimate WhatsApp Business Platform messaging cost by market, category, volume and provider fees.
- [WhatsApp Commerce Journeys](skills/whatsapp-commerce-journeys/SKILL.md): Draft consent-aware WhatsApp Business ecommerce workflows for order updates, support, and post-purchase follow-up.
- [WhatsApp Message Experiments](skills/whatsapp-message-experiments/SKILL.md): Plan WhatsApp Business messaging experiments for templates, response rates, lead quality and conversion.

## Install

Load this folder as a Claude plugin wherever local plugins are supported. For an Agent Skills-compatible client, install the individual folders under `skills/` using that client’s skill setup. No credentials or API connection are required to use the guidance.

## Try it

> Draft a WhatsApp appointment reminder and a separate re-engagement message. Explain the likely category for each, flag what needs verification, and don't send either.

See the [worked example](examples/appointment-and-reporting.md) and [official sources](references/official-docs.md).

## Guardrails

Use authorized data and redacted examples. Respect consent and opt-outs. Check the applicable messaging window and template approval before recommending a send. Do not collect secrets, contact lists, or sensitive transcripts, and do not bypass approval or enforcement.

Made by [Automations.app](https://automations.app/). Independent skill pack, not affiliated with or endorsed by Meta or WhatsApp. MIT.
