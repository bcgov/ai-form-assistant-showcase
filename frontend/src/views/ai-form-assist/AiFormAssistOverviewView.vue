<script setup lang="ts">
import { storeToRefs } from 'pinia';
import { CalloutSection, FeatureCard, PageHero, ProcessSteps } from '@/components/content';
import { useAuthStore } from '@/store';
import { RouteNames } from '@/utils/constants';

const { getIsAuthenticated } = storeToRefs(useAuthStore());
const capabilities = [
  {
    icon: 'bolt',
    title: 'Real-time guidance',
    description: 'Provides plain-language guidance and answers based on approved information.'
  },
  {
    icon: 'check-circle',
    title: 'Smart validation',
    description: 'Helps identify missing or inconsistent information before submission.'
  },
  {
    icon: 'cog',
    title: 'Automated logic',
    description: 'Uses business rules and tools, such as calculations, to provide relevant guidance.'
  },
  {
    icon: 'shield',
    title: 'Policy-based assistance',
    description: 'Answers questions using approved program content and business rules.'
  },
  {
    icon: 'user',
    title: 'Context-aware support',
    description: 'Use available context to provide more relevant responses.'
  },
  {
    icon: 'sitemap',
    title: 'Specialized support',
    description: 'Uses different AI capabilities to handle different types of questions and tasks.'
  }
];
const howItWorks = [
  {
    title: 'Your team provides program information',
    description:
      'Your team provides the approved content and business rules the assistant will use. For AI Form Assist, this also includes information about the form and its fields.'
  },
  {
    title: 'People ask questions',
    description:
      'The AI assistant identifies what the person is asking and determines which information or capabilities are needed to respond. For AI Form Assist, it can also use the current step and entered information to guide the response.'
  },
  {
    title: 'The assistant provides answers and guidance',
    description:
      'The AI assistant answers using approved program content. The relevant information is combined into a single response. For AI Form Assist, it can suggest values to help complete fields. The conversation is kept for the session.'
  }
];
const programAreas = [
  'Land Authorizations',
  'Mining Permits',
  'Habitat & Wildlife Permits',
  'Forestry & Range Authorizations',
  'Transportation Permits',
  'Environmental Assessments',
  'Online Forms & Digital Intake Services'
];
const goodFitSignals = [
  'Complex application forms or permit processes',
  'Frequent applicant questions before submission',
  'High rates of incomplete or unclear applications',
  'Program rules that can be explained using approved guidance',
  'Staff time spent following up for missing information',
  'A need to improve applicant experience without rebuilding the full system'
];
</script>

<template>
  <div class="w-full max-w-[75rem]">
    <PageHero title="AI Form Assist">
      A ready-to-use AI assistant that provides answers and guidance using your program's information. Help people find
      information or complete government web forms without building your own AI application.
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
      <h2>Service overview</h2>
      <p>
        AI Form Assist is a reusable, multi-agent AI service that helps applicants complete complex government forms and
        permit applications. Developed as a common service through Connected Services BC, it adds an intelligent
        assistant to e-permitting solutions, online forms, and legacy platforms without requiring major system changes.
      </p>
      <p>
        The Assistant provides real-time, policy-informed guidance and validation throughout the application form,
        helping applicants submit higher-quality responses while reducing support demands on government staff.
      </p>
    </section>
    <section class="content-section">
      <h2>Key features</h2>
      <div class="mt-4 grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
        <FeatureCard
          v-for="capability in capabilities"
          :key="capability.title"
          :icon="capability.icon"
          :title="capability.title"
        >
          {{ capability.description }}
        </FeatureCard>
      </div>
    </section>
    <section class="content-section">
      <h2>How it works</h2>
      <ProcessSteps :steps="howItWorks" />
      <h3>Use cases</h3>
      <p>AI Form Assist can support different programs and services.</p>
      <div class="mt-4 grid grid-cols-1 gap-6 sm:grid-cols-2">
        <FeatureCard
          icon="list-check"
          title="Forms and permit applications"
        >
          Help people complete online forms.
          <span class="mt-2 block">
            <router-link :to="{ name: RouteNames.AI_FORM_ASSIST_DEMO }">Try the demo →</router-link>
          </span>
        </FeatureCard>
        <FeatureCard
          icon="comment"
          title="Knowledge-base questions"
        >
          Answer questions using approved information.
        </FeatureCard>
      </div>
    </section>
    <section class="content-section">
      <h2>Designed for government programs</h2>
      <p>
        AI Form Assist is designed as a reusable platform that can support a wide range of government programs and
        permitting processes.
      </p>
      <div class="mt-4 flex flex-wrap gap-2">
        <span
          v-for="area in programAreas"
          :key="area"
          class="inline-flex min-h-8 items-center rounded-full border border-[var(--bc-border)] bg-[var(--bc-surface-light)] px-4 text-sm text-[var(--bc-blue)]"
        >
          {{ area }}
        </span>
      </div>
    </section>
    <CalloutSection title="AI Form Assist may be a good fit if your program has:">
      <ul class="mt-4 list-disc pl-6">
        <li
          v-for="signal in goodFitSignals"
          :key="signal"
        >
          {{ signal }}
        </li>
      </ul>
      <router-link
        :to="{ name: RouteNames.CONTACT }"
        class="btn btn-primary mt-4"
      >
        Get Connected
      </router-link>
    </CalloutSection>
    <section class="content-section">
      <h2>Next steps</h2>
      <div class="mt-4 grid grid-cols-1 gap-6 sm:grid-cols-3">
        <FeatureCard
          title="Onboarding"
          :to="{ name: RouteNames.AI_FORM_ASSIST_ONBOARDING }"
          arrow
        >
          Learn what your team needs to provide and what to expect.
        </FeatureCard>
        <FeatureCard
          title="Technical information"
          :to="{ name: RouteNames.AI_FORM_ASSIST_TECHNICAL }"
          arrow
        >
          View architecture, integration, and implementation details.
        </FeatureCard>
        <FeatureCard
          title="Try AI Form Assist"
          :to="{ name: RouteNames.AI_FORM_ASSIST_DEMO }"
          :locked="!getIsAuthenticated"
          arrow
        >
          See AI Form Assist working in a government form.
        </FeatureCard>
      </div>
    </section>
  </div>
</template>
