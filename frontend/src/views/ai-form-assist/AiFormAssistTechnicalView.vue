<script setup lang="ts">
import { storeToRefs } from 'pinia';
import architectureDiagram from '@/assets/images/ai-form-assist-architecture.jpg';
import { DiagramFigure, PageHero, ProcessSteps } from '@/components/content';
import { useAuthStore } from '@/store';
import { RouteNames } from '@/utils/constants';

const { getIsAuthenticated } = storeToRefs(useAuthStore());
const requestSteps = [
  {
    title: 'AI Form Assist loads',
    description:
      'The web form loads a small client JavaScript, which places the chat assistant on the page and tracks which form step the applicant is on.'
  },
  {
    title: 'The tenant is verified',
    description:
      'The AI Form Assist API looks up the client profile in Azure Cosmos DB and only accepts requests from approved web addresses.'
  },
  {
    title: 'The question is routed',
    description:
      'The Orchestrator Agent determines what the applicant is asking about and chooses which specialized agents should respond.'
  },
  {
    title: 'Specialized agents respond',
    description:
      "The Conversation Agent answers from approved program content using Azure AI Search. For form implementations, the Form Support Agent uses the step's form definition, prompts and tools, such as a fee calculator, to explain fields and suggest values."
  },
  {
    title: 'Responses are combined',
    description:
      'The responses are combined into a single answer. Suggested values can be filled into the form, and the conversation is kept for the session.'
  }
];
const integrationSnippet =
  '<script type="module" src="https://<client-script-host>/scripts/tenants/<tenant>/client.js"></' + 'script>';
</script>

<template>
  <div class="w-full max-w-[75rem]">
    <PageHero title="Technical Information for AI Form Assist">
      AI Form Assist can be integrated with government websites, forms, and applications. Each program is configured
      with its own approved content, settings, and capabilities.
      <template #actions>
        <router-link
          :to="{ name: RouteNames.AI_FORM_ASSIST_DEMO }"
          class="btn btn-primary"
        >
          Try the demo
          <template v-if="!getIsAuthenticated">
            <i
              class="pi pi-lock"
              aria-hidden="true"
            />
            <span class="sr-only">(login required)</span>
          </template>
        </router-link>
      </template>
    </PageHero>
    <section class="content-section">
      <h2>Technical overview</h2>
      <p>
        AI Form Assist is a reusable, multi-agent AI service. It uses a multi-tenant framework of specialized AI agents
        to provide guidance based on approved program content and, when integrated with a form, the applicant's current
        form step.
      </p>
      <p>
        A client JavaScript connects the web application to AI Form Assist. Requests are verified against the tenant's
        client profile and routed through the AI Form Assist API to the appropriate specialized agents.
      </p>
    </section>
    <section
      id="architecture"
      class="content-section"
    >
      <h2>Architecture</h2>
      <p>
        Requests from client web applications go through a public API to the Orchestrator Agent, which routes them to
        specialized agents. Each tenant's client profile defines its approved web addresses, enabled agents, prompts,
        knowledge index, and form definitions, so programs share one platform while keeping their configuration and
        content separate.
      </p>
      <DiagramFigure
        :src="architectureDiagram"
        alt="AI Form Assist architecture"
        caption="High-level architecture showing the public API, the Orchestrator and specialized agents, tenant client profiles, the knowledge index, and prompts and form definitions in Blob Storage."
        full-size
      />
    </section>
    <section class="content-section">
      <h2>How a request is processed</h2>
      <ProcessSteps :steps="requestSteps" />
    </section>
    <section class="content-section">
      <h2>Client Integration</h2>

      <p>Integrating AI Form Assist involves the following components:</p>
      <ul class="list-disc space-y-4 pl-6">
        <li>
          <strong>Client JavaScript:</strong>
          Add a script tag to your web page's HTML head to load your tenant's client script. The script can be
          customized for your form and configured with your AIFA tenant ID.
          <pre><code>{{ integrationSnippet }}</code></pre>
        </li>
        <li>
          <strong>Configured knowledge source:</strong>
          Provide approved documents or website content for the assistant to use when answering questions. The tenant's
          client profile identifies the knowledge index.
        </li>
        <li>
          <strong>Form definition:</strong>
          For form support, provide a JSON definition for each form step describing its fields and their context. Field
          IDs must match the form's HTML identifiers; optional
          <code>data-id</code>
          attributes can help the assistant identify fields more reliably.
        </li>
        <li>
          <strong>Prompt templates:</strong>
          Provide templates with instructions and context for each form step to guide the assistant's responses.
        </li>
      </ul>
      <p>
        See the
        <router-link :to="{ name: RouteNames.AI_FORM_ASSIST_ONBOARDING, hash: '#what-youll-bring' }">
          onboarding information
        </router-link>
        for more details.
      </p>
    </section>
  </div>
</template>
