<script setup lang="ts">
const transactions = [
  {
    date: new Date('2026-11-01T09:15:00').toDateString(),
    name: 'Monthly Salary',
    description: 'November payroll deposit',
    source: 'Acme Corp',
    type: 'INCOME',
    amount: 3450.00
  },
  {
    date: new Date('2026-11-02T14:20:00').toDateString(),
    name: 'Frozen Yogurt',
    description: null,
    source: 'Marcells',
    type: 'EXPENSE',
    amount: -7.50
  },
  {
    date: new Date('2026-11-03T08:00:00').toDateString(),
    name: 'Apartment Rent',
    description: 'Monthly lease payment',
    source: 'City Living Properties',
    type: 'EXPENSE',
    amount: -1250.00
  },
  {
    date: new Date('2026-11-04T18:45:00').toDateString(),
    name: 'Weekly Groceries',
    description: 'Produce, dairy, and pantry staples',
    source: 'Fresh Market',
    type: 'EXPENSE',
    amount: -84.32
  },
  {
    date: new Date('2026-11-05T11:10:00').toDateString(),
    name: 'Freelance Web Design',
    description: 'Landing page wireframe milestone',
    source: 'Client Studio',
    type: 'INCOME',
    amount: 600.00
  },
  {
    date: new Date('2026-11-06T07:50:00').toDateString(),
    name: 'Morning Espresso',
    description: null,
    source: 'Bean & Brew',
    type: 'EXPENSE',
    amount: -4.25
  },
  {
    date: new Date('2026-11-07T16:30:00').toDateString(),
    name: 'Electricity Bill',
    description: 'October billing cycle',
    source: 'Metro Power',
    type: 'EXPENSE',
    amount: -92.18
  },
  {
    date: new Date('2026-11-08T13:05:00').toDateString(),
    name: 'Used Monitor Sale',
    description: 'Sold 24-inch IPS display',
    source: 'Local Marketplace',
    type: 'INCOME',
    amount: 120.00
  },
  {
    date: new Date('2026-11-09T20:15:00').toDateString(),
    name: 'Streaming Subscription',
    description: null,
    source: 'StreamFlix',
    type: 'EXPENSE',
    amount: -15.99
  },
  {
    date: new Date('2026-11-10T12:40:00').toDateString(),
    name: 'Lunch Bowl',
    description: 'Takeout order',
    source: 'Green Kitchen',
    type: 'EXPENSE',
    amount: -14.80
  },
  {
    date: new Date('2026-11-11T17:00:00').toDateString(),
    name: 'Transit Pass',
    description: 'Monthly commuter card reload',
    source: 'City Metro',
    type: 'EXPENSE',
    amount: -58.00
  },
  {
    date: new Date('2026-11-12T10:00:00').toDateString(),
    name: 'Dividend Payout',
    description: 'Quarterly ETF distribution',
    source: 'Vanguard Brokerage',
    type: 'INCOME',
    amount: 88.45
  },
  {
    date: new Date('2026-11-13T19:30:00').toDateString(),
    name: 'Dinner with Friends',
    description: null,
    source: 'Osteria Roma',
    type: 'EXPENSE',
    amount: -46.50
  },
  {
    date: new Date('2026-11-14T15:12:00').toDateString(),
    name: 'Running Shoes',
    description: 'Replacement road trainers',
    source: 'Runners Hub',
    type: 'EXPENSE',
    amount: -135.00
  },
  {
    date: new Date('2026-11-15T09:00:00').toDateString(),
    name: 'Mid-Month Bonus',
    description: 'Project completion incentive',
    source: 'Acme Corp',
    type: 'INCOME',
    amount: 400.00
  },
  {
    date: new Date('2026-11-16T14:50:00').toDateString(),
    name: 'Bookstore Purchase',
    description: null,
    source: 'PageTurners',
    type: 'EXPENSE',
    amount: -24.95
  },
  {
    date: new Date('2026-11-17T08:30:00').toDateString(),
    name: 'Internet Service',
    description: 'Fiber 500Mbps plan',
    source: 'FastNet ISP',
    type: 'EXPENSE',
    amount: -49.99
  },
  {
    date: new Date('2026-11-18T16:05:00').toDateString(),
    name: 'Cashback Reward',
    description: 'Credit card statement credit',
    source: 'Prime Bank',
    type: 'INCOME',
    amount: 32.10
  },
  {
    date: new Date('2026-11-19T11:45:00').toDateString(),
    name: 'Pharmacy Essentials',
    description: 'Vitamins and cold medicine',
    source: 'CarePlus Pharmacy',
    type: 'EXPENSE',
    amount: -28.60
  },
  {
    date: new Date('2026-11-20T18:10:00').toDateString(),
    name: 'Gym Membership',
    description: null,
    source: 'IronWorks Fitness',
    type: 'EXPENSE',
    amount: -45.00
  },
  {
    date: new Date('2026-11-21T21:00:00').toDateString(),
    name: 'Cinema Tickets',
    description: 'Two evening show tickets',
    source: 'Grand Theater',
    type: 'EXPENSE',
    amount: -31.00
  },
  {
    date: new Date('2026-11-22T10:30:00').toDateString(),
    name: 'Tutoring Session',
    description: 'JavaScript mentoring (2 hours)',
    source: 'CodeMentor',
    type: 'INCOME',
    amount: 90.00
  },
  {
    date: new Date('2026-11-23T13:20:00').toDateString(),
    name: 'Bakery Treats',
    description: null,
    source: 'Golden Crust',
    type: 'EXPENSE',
    amount: -11.40
  },
  {
    date: new Date('2026-11-24T17:40:00').toDateString(),
    name: 'Phone Plan',
    description: 'Unlimited data mobile bill',
    source: 'ClearSignal Mobile',
    type: 'EXPENSE',
    amount: -35.00
  },
  {
    date: new Date('2026-11-25T15:00:00').toDateString(),
    name: 'Expense Reimbursement',
    description: 'Travel receipt refund',
    source: 'Acme Corp',
    type: 'INCOME',
    amount: 145.75
  },
  {
    date: new Date('2026-11-26T12:15:00').toDateString(),
    name: 'Hardware Supplies',
    description: 'Paint roller and wall hooks',
    source: 'BuildIt Depot',
    type: 'EXPENSE',
    amount: -38.90
  },
  {
    date: new Date('2026-11-27T19:05:00').toDateString(),
    name: 'Pizza Night',
    description: null,
    source: 'Slice House',
    type: 'EXPENSE',
    amount: -26.00
  },
  {
    date: new Date('2026-11-28T14:10:00').toDateString(),
    name: 'Savings Interest',
    description: 'High-yield account monthly interest',
    source: 'Prime Bank',
    type: 'INCOME',
    amount: 18.62
  },
  {
    date: new Date('2026-11-29T16:45:00').toDateString(),
    name: 'Haircut',
    description: null,
    source: 'Studio Cuts',
    type: 'EXPENSE',
    amount: -30.00
  },
  {
    date: new Date('2026-11-30T11:00:00').toDateString(),
    name: 'Cloud Storage',
    description: '2TB annual backup plan',
    source: 'CloudSafe',
    type: 'EXPENSE',
    amount: -99.99
  }
];

const headers = [
  {
    title: 'Date',
    value: 'date',
    sortable: true,
    width: '150px',
  },
  {
    title: 'Name',
    value: 'name',
    sortable: true,
    width: '150px',
  },
  {
    title: 'Description',
    value: 'description',
    sortable: true,
    width: '150px',
  },
  {
    title: 'Source',
    value: 'source',
    sortable: true,
    width: '150px',
  },
  {
    title: 'Amount',
    value: 'amount',
    sortable: true,
    width: '100px',
  },
  { title: '', key: 'actions', sortable: false },
];

const currencyFormatter = new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD'
})

function formatCurrency(amount: number) {
  return currencyFormatter.format(amount)
}

function add() {
  console.log('Test');
}

</script>

<template>
  <div class="center-container d-flex justify-center">
    <v-sheet class="pa-3" style="width: fit-content; max-width: 100%;" elevation="2" rounded>
      <v-data-table :headers="headers" :items="transactions" :items-per-page="10" :items-per-page-options="[10, 25, 50]"
        sort-asc-icon="mdi-sort-ascending" sort-desc-icon="mdi-sort-descending" sort-icon="mdi-swap-vertical"
        first-icon="mdi-arrow-collapse-left" items-per-page-text="Desserts per page"
        last-icon="mdi-arrow-collapse-right" next-icon="mdi-arrow-right" prev-icon="mdi-arrow-left" show-current-page>
        <template v-slot:top>
          <v-btn class="me-2" prepend-icon="mdi-plus" rounded="lg" text="ADD" border @click="add"></v-btn>
        </template>
        <template v-slot:item.actions="{ item }">
          <div class="d-flex ga-2 justify-end">
            <v-icon color="medium-emphasis" icon="mdi-pencil" size="small" @click="add"></v-icon>

            <v-icon color="medium-emphasis" icon="mdi-delete" size="small" @click="add"></v-icon>
          </div>
        </template>
      </v-data-table>
    </v-sheet>
  </div>
</template>