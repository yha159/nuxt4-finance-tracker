<script setup lang="ts">
import { categories, types } from "~/utils/constant";
import { z } from "zod";

const props = defineProps({
  modalValue: Boolean,
});

const emit = defineEmits(["update:modalValue", "saved"]);

const defaultSchema = z.object({
  created_at: z.string(),
  description: z.string().optional(),
  amount: z.number().positive("Amount needs to be more than 0"),
});

const incomeSchema = z.object({
  type: z.literal("Income"),
});

const expenseSchema = z.object({
  type: z.literal("Expense"),
  category: z.enum(categories), // ✅ fixed typo here
});

const investmentSchema = z.object({
  type: z.literal("Investment"),
});

const savingsSchema = z.object({
  type: z.literal("Saving"),
});

const schema = z.intersection(
  z.discriminatedUnion("type", [
    incomeSchema,
    expenseSchema,
    investmentSchema,
    savingsSchema,
  ]),
  defaultSchema
);

const isOpen = computed({
  get: () => props.modalValue,
  set: (value) => {
    if (!value) resetForm();
    emit("update:modalValue", value);
  },
});

const form = ref();
const isLoading = ref(false);
const supabase = useSupabaseClient();
const toast = useToast();

const initialState = {
  type: undefined,
  amount: 0,
  created_at: undefined,
  description: undefined,
  category: undefined,
};

const state = ref({ ...initialState });

const resetForm = () => {
  Object.assign(state.value, initialState);
  form.value?.clear?.();
};

const save = async () => {
  if (form.value?.errors?.length) return;

  isLoading.value = true;
  try {
    const { error } = await supabase
      .from("transactions")
      .upsert({ ...state.value });

    if (!error) {
      toast.add({
        title: "Transaction saved",
        icon: "i-heroicons-check-circle",
      });

      emit("saved");
      return;
    }

    throw error;
  } catch (e: any) {
    toast.add({
      title: "Transaction not saved",
      description: e.message ?? "Something went wrong",
      icon: "i-heroicons-exclamation-circle",
      color: "error",
    });
  } finally {
    isOpen.value = false;
    isLoading.value = false;
  }
};
</script>

<template>
  <UModal v-model:open="isOpen">
    <template #header> Add Transaction </template>

    <template #body>
      <!-- ✅ Accessibility description to fix warning -->
      <p id="transaction-description" class="text-sm text-gray-500 mb-4">
        Fill out the form to add a new transaction.
      </p>

      <UForm
        :state="state"
        :schema="schema"
        ref="form"
        @submit="save"
        aria-describedby="transaction-description"
      >
        <UFormField
          label="Transaction Type"
          :required="true"
          name="type"
          class="mb-4"
        >
          <USelect
            placeholder="Select the transaction type"
            :items="types"
            class="w-full"
            v-model="state.type"
          />
        </UFormField>

        <UFormField label="Amount" :required="true" name="amount" class="mb-4">
          <UInput
            type="number"
            placeholder="Amount"
            class="w-full"
            v-model.number="state.amount"
          />
        </UFormField>

        <UFormField
          label="Transaction date"
          :required="true"
          name="created_at"
          class="mb-4"
        >
          <UInput
            type="date"
            placeholder="Transaction date"
            class="w-full"
            icon="i-heroicons-calendar-days-20-solid"
            v-model="state.created_at"
          />
        </UFormField>

        <UFormField label="Description" name="description" class="mb-4">
          <UInput
            type="text"
            placeholder="Description"
            class="w-full"
            v-model="state.description"
          />
        </UFormField>

        <UFormField
          v-if="state.type === 'Expense'"
          label="Category"
          :required="true"
          name="category"
          class="mb-4"
        >
          <USelect
            placeholder="Select a category"
            :items="categories"
            class="w-full"
            v-model="state.category"
          />
        </UFormField>

        <UButton
          type="submit"
          color="primary"
          variant="solid"
          label="Save"
          :loading="isLoading"
        />
      </UForm>
    </template>
  </UModal>
</template>
