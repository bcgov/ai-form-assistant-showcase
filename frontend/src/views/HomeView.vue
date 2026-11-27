<script setup lang="ts">
import { CalloutSection, FeatureCard, PageHero } from '@/components/content';
import { RouteNames } from '@/utils/constants';

const services = [
  {
    icon: 'file-edit',
    title: 'AI Form Assist',
    to: { name: RouteNames.AI_FORM_ASSIST },
    description:
      'An AI assistant for government web forms, offering plain-language answers, help entries, and suggested field values.'
  },
  {
    icon: 'server',
    title: 'AI Services Hub',
    to: { name: RouteNames.AI_SERVICES_HUB },
    description:
      'A secure way for technical teams to access shared government AI services when building their own AI solutions.'
  }
];

const values = [
  {
    icon: 'lock',
    title: 'Secure by Design',
    description: "Each program's data stays separated and protected on our shared government platform."
  },
  {
    icon: 'clone',
    title: 'Reuse Over Rebuild',
    description:
      'Shared products and technology reduce the need for teams to build, host and support the same AI capabilities.'
  },
  {
    icon: 'check-circle',
    title: 'Responsible and Compliant',
    description:
      'Privacy, security, auditing and cost management are built in, with monitoring and usage tracking for every service.'
  },
  {
    icon: 'chart-line',
    title: 'Built to Scale',
    description:
      'Services that grow with increasing amounts of information, users and new AI use cases across ministries.'
  },
  {
    icon: 'users',
    title: 'Shared Innovation',
    description:
      'Collaboration across ministries and Connected Services BC, while each program maintains the governance and control it needs.'
  }
];

const orgLevels = [
  { level: 'Ministry', name: "Ministry of Citizens' Services (CITZ)" },
  { level: 'Organization', name: 'Connected Services BC (CSBC)' },
  { level: 'Division', name: 'Economic Opportunities Division' },
  { level: 'Our team', name: 'Common AI Products and Services (CAPS)', current: true }
];
</script>

<template>
  <div class="w-full max-w-[75rem]">
    <PageHero title="AI Common Service for B.C. government teams">
      Secure, scalable, government-managed AI services that help ministries and program areas build AI-powered
      solutions.
      <template #actions>
        <router-link
          :to="{ name: RouteNames.CONTACT }"
          class="btn btn-primary"
        >
          Get connected
        </router-link>
      </template>
    </PageHero>

    <section
      id="services"
      class="content-section"
    >
      <h2>Featured services</h2>
      <div class="mt-4 grid grid-cols-1 gap-6 sm:grid-cols-2">
        <FeatureCard
          v-for="service in services"
          :key="service.title"
          :icon="service.icon"
          :title="service.title"
          :to="service.to"
        >
          {{ service.description }}
        </FeatureCard>
      </div>
      <h3 class="pt-5">Which service is right for you?</h3>
      <p>Contact the AI Common Service team if you're unsure which of these services fits your needs.</p>
      <div class="mt-4 overflow-x-auto">
        <table class="content-table min-w-[42rem]">
          <thead>
            <tr>
              <th scope="col"></th>
              <th scope="col">AI Form Assist</th>
              <th scope="col">AI Services Hub</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <th scope="row">Service</th>
              <td>Ready-to-use AI assistant that works with your business information</td>
              <td>Building blocks for your own application</td>
            </tr>
            <tr>
              <th scope="row">Best for</th>
              <td>Teams that want an assistant without building an application</td>
              <td>Teams building their own AI application</td>
            </tr>
            <tr>
              <th scope="row">Technical knowledge</th>
              <td>You don't need AI or development expertise</td>
              <td>Development knowledge may be required</td>
            </tr>
            <tr>
              <th scope="row">Learn more</th>
              <td><router-link :to="{ name: RouteNames.AI_FORM_ASSIST }">Explore AI Form Assist →</router-link></td>
              <td><router-link :to="{ name: RouteNames.AI_SERVICES_HUB }">Explore AI Services Hub →</router-link></td>
            </tr>
          </tbody>
        </table>
      </div>
      <router-link
        :to="{ name: RouteNames.CONTACT }"
        class="btn btn-secondary mt-4"
      >
        Contact us
      </router-link>
    </section>

    <section class="content-section">
      <h2>Design principles</h2>
      <div class="mt-6 flex flex-col gap-6">
        <FeatureCard
          v-for="value in values"
          :key="value.title"
          :icon="value.icon"
          :title="value.title"
          compact
        >
          {{ value.description }}
        </FeatureCard>
      </div>
    </section>

    <section class="content-section">
      <h2>About us</h2>
      <p>
        The Common AI Products and Services (CAPS) team is part of the Economic Opportunities Division of Connected
        Services BC, Ministry of Citizens' Services.
      </p>
      <ol class="mt-6 flex list-none flex-col items-center p-0 md:flex-row md:items-stretch md:gap-6">
        <li
          v-for="(org, index) in orgLevels"
          :key="org.name"
          class="relative flex w-full flex-col items-center md:flex-1"
        >
          <div
            v-if="index > 0"
            class="h-6 w-px bg-[var(--bc-border-medium)] md:absolute md:top-1/2 md:right-full md:h-px md:w-6"
            aria-hidden="true"
          />
          <div
            class="w-full max-w-sm rounded px-6 py-3 text-center md:flex md:max-w-none md:grow md:flex-col md:justify-center md:px-4"
            :class="
              org.current
                ? 'border-2 border-[var(--bc-gold)] bg-[var(--bc-surface-light)] font-bold'
                : 'border border-[var(--bc-border)] bg-white'
            "
          >
            <span class="block text-xs font-normal uppercase tracking-wide text-[var(--bc-text-secondary)]">
              {{ org.level }}
            </span>
            {{ org.name }}
          </div>
        </li>
      </ol>
      <h3>Our vision</h3>
      <p>
        Every ministry and program area should be able to use AI safely and quickly, without building it from scratch.
        We provide shared, government-managed AI products and services for document search, finding information, form
        assistance and other AI enabled uses, while meeting government security, privacy, and compliance requirements.
      </p>
    </section>

    <CalloutSection title="Ready to explore AI for your program area?">
      <p class="mt-2">
        Whether you are evaluating an AI opportunity, building a proof of concept, or scaling an existing solution, the
        AI Common Service provides a secure foundation for government AI initiatives.
      </p>
      <router-link
        :to="{ name: RouteNames.CONTACT }"
        class="btn btn-primary mt-4"
      >
        Get Connected
      </router-link>
    </CalloutSection>
  </div>
</template>
