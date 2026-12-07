<script setup lang="ts">
import { storeToRefs } from 'pinia';
import { CalloutSection, PageHero, ProcessSteps } from '@/components/content';
import { useAuthStore } from '@/store';
import { RouteNames } from '@/utils/constants';

const { getIsAuthenticated } = storeToRefs(useAuthStore());
const requirements = [
  {
    item: 'Program information',
    purpose:
      'Approved policies, guidance, web content and other information that AI Form Assist can use to answer questions.'
  },
  {
    item: 'Service or form information',
    purpose:
      "Information about the service you're supporting. For forms, this includes the steps, fields, and information applicants need to provide."
  },
  {
    item: 'Common questions and guidance',
    purpose:
      'Examples of what people commonly need help with and the guidance your program wants AI Form Assist to provide.'
  },
  {
    item: 'Program contacts and reviewers',
    purpose:
      'Program staff and subject-matter experts who can answer questions and review AI Form Assist responses during testing.'
  },
  {
    item: 'Technical contact',
    purpose:
      'Someone who can support integration with your website, form or application where technical changes are needed.'
  }
];
const onboardingSteps = [
  {
    title: 'Intake',
    description:
      'Meet with us to discuss your program, the people you support and what you want AI Form Assist to help with.'
  },
  {
    title: 'Discovery and scope',
    description:
      'Together, we identify what AI Form Assist will support, the program information it will use and the types of guidance it should provide.'
  },
  {
    title: 'Prepare your content',
    description:
      'Your team provides approved program information and guidance. We work together to prepare and refine the content AI Form Assist will use.'
  },
  {
    title: 'Set up AI Form Assist',
    description: 'We configure AI Form Assist for your program based on the agreed scope, content, and capabilities.'
  },
  {
    title: 'Integrate and test',
    description:
      'We integrate AI Form Assist with your service. Your subject-matter experts test the experience and review responses while we tune the prompts.'
  },
  {
    title: 'Go live',
    description: 'Once testing is complete and your team is ready, AI Form Assist is prepared for production use.'
  }
];
const roles = [
  ['Provides program information and guidance', 'Guides the onboarding process'],
  ['Provides subject-matter expertise', 'Helps define scope and requirements'],
  ['Reviews AI responses', 'Configures AI Form Assist'],
  ['Participates in testing', 'Supports testing and refinement'],
  ['Supports program-specific integration needs', 'Provides integration and technical support'],
  [
    'Has a Privacy Impact Assessment if your users will be sharing or reading personal information in the chat interface',
    'Keeps its own active PIA and STRA covering non-PII use.'
  ]
];
</script>

<template>
  <div class="w-full max-w-[75rem]">
    <PageHero title="Onboarding to AI Form Assist">
      Learn what your team will need to provide, how we'll work together and what to expect when setting up AI Form
      Assist.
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
    <!-- <section class="content-section">
      <h2>Before you start</h2>
      <p>
        Before onboarding begins, your team will need to identify what you want AI Form Assist to help with and provide
        the program information it will use to support people.
      </p>
    </section> -->
    <section
      id="what-youll-bring"
      class="content-section"
    >
      <h2>What your team brings</h2>
      <div class="mt-4 overflow-x-auto">
        <table class="content-table min-w-[36rem]">
          <thead>
            <tr>
              <th scope="col">What your team provides</th>
              <th scope="col">Why it's needed</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="row in requirements"
              :key="row.item"
            >
              <th scope="row">{{ row.item }}</th>
              <td>{{ row.purpose }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
    <section class="content-section">
      <h2>How onboarding works</h2>
      <ProcessSteps :steps="onboardingSteps" />
    </section>
    <section class="content-section">
      <h2>Roles and responsibilities</h2>
      <p>
        Your team and the Common AI Products and Services (CAPS) team work together throughout onboarding, testing, and
        launch.
      </p>
      <div class="mt-4 overflow-x-auto">
        <table class="content-table min-w-[36rem]">
          <thead>
            <tr>
              <th scope="col">Your team</th>
              <th scope="col">Our team</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="role in roles"
              :key="role[0]"
            >
              <td>{{ role[0] }}</td>
              <td>{{ role[1] }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
    <CalloutSection title="Get started">
      <p class="mt-2">
        Contact the AI Common Service team to discuss your program, what you want AI Form Assist to support and your
        next steps for onboarding.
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
