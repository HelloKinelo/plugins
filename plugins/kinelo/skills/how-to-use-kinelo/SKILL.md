---
name: how-to-use-kinelo
description: What Kinelo is and what its tools do. Relevant when the user asks about their company, team or business context; about colleagues, people's roles or the organization's AI Coworkers; about workstreams, projects or work in progress; about decisions, meetings, documents or tickets inside the organization; or about a short identifier such as ABC-123.
---

# Kinelo

Kinelo holds an organization's working context: meeting transcripts, documents, ticketing and messaging systems, and organizational memory. It also runs the organization's AI Coworkers, and it can put questions to the people who work there. Each person signs in to the Kinelo connection with their own account.

## AI Coworkers

- Kinelo calls its AI team members Coworkers. Each Coworker is addressable and owns a scope of work.
- The root Coworker is the organization-wide Coworker. A chief-of-staff Coworker serves one person. Other Coworkers each own a domain or function; when a Coworker has stated its remit, its `routingBlurb` describes it.

## Tools

Each person's connection has a tool group. New connections get `basic`. A person can switch their own connection to `advanced` or `external_coding_agent`. `advanced` adds resource lookups and read-only workstream tools: listing, opening and searching workstreams and reading their events and available actions. `external_coding_agent` adds the tools that create and drive workstreams. The `basic` group holds:

- `message_coworker` sends a message to a Coworker. Without `coworker_resource_id` it reaches the caller's own chief of staff, or the root Coworker when no chief of staff is elected. `status` is `answered` (the reply is in `message`), `working` (the reply will appear later on the same `conversation_id`), `queued` (the Coworker is still on an earlier message) or `failed` (no answer is coming). Passing a `conversation_id` continues that conversation.
- `message_coworker_replies` returns the replies on a conversation that have not been collected yet; a reply it has returned is not returned again. Its `state` is `ready` (replies were returned), `pending` (no reply is ready, but work is still active or queued, or another uncollected reply was observed) or `empty` (no reply is ready and no known work remains). Each `message_coworker` send is separate work, including a send of the same text: sent again with `conversation_id` while the Coworker is still working, it comes back `queued`; sent again without it, it starts a separate conversation, and the reply to the first send is still filed under the original `conversation_id`.
- `coworker_list` and `coworker_get` return the organization's Coworkers and what each one covers.
- `search_knowledge_base` answers one question from the knowledge base's pages and recorded assertions in a single call. Its `recordInterest` option records the question as a knowledge interest, visible to the knowledge base's maintainers.
- `kb_list` and `kb_read` browse and open knowledge base pages.
- `manual_list` and `manual_read` list and open the pages of Kinelo's manual, which explains how Kinelo itself works.
- `get_annotations` resolves the annotation ids that `kb_read` and `search_knowledge_base` return.
- `list_documents` and `get_document` open the documents that other results point to.
- `identifier_namespaces` lists this organization's configured workstream prefix and connected issue-tracker team keys: the candidate systems for a short identifier.
- `who_am_i` returns the signed-in identity: its resourceId, name, capabilities and permissions.
- `realm_list`, `realm_get` and `realm_members_list` return the realms the person can access and their members: people, Coworkers and agents.
- `get_tool_docs` returns the longer usage documentation for a tool.

## Workstreams

- A workstream is a durable record of one piece of work with a goal, which a person or a Coworker can own. It moves through states toward completion, and some state changes wait at gates for evidence or a person's approval.
- Each workstream has a short ID shaped `<PREFIX>-<number>`. The workstream tools are on connections whose tool group includes them.

## Short identifiers

- Workstreams, the issue tracker and other systems all mint identifiers shaped `<PREFIX>-<number>`, and the prefixes are set per organization. The shape alone does not show which system minted an identifier or what kind of object it names.
- `identifier_namespaces` gives the candidate systems for a prefix. The same prefix can belong to more than one system, so its answer can stay ambiguous.
