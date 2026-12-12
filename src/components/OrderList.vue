<template>
  <div class="order-list" v-if="hasOrders">
    <p class="order-count">{{ orders.length }} orders waiting, newest first</p>
    <table>
      <thead>
        <tr>
          <th>Order ID</th>
          <th>Placed</th>
          <th>Customer ID</th>
          <th>Status</th>
          <th>Total (CAD)</th>
        </tr>
      </thead>
      <tr v-for="order in sortedOrders" :key="order.orderId">
        <td><router-link :to="`/order/${order.orderId}`">{{ order.orderId }}</router-link></td>
        <td>{{ formatTime(order.createdAt) }}</td>
        <td>{{ order.customerId }}</td>
        <td>{{ statusLabel(order.status) }}</td>
        <td>${{ orderTotal(order) }}</td>
      </tr>
    </table>
  </div>
  <div class="order-list" v-else>
    <h3>No orders to process</h3>
  </div> 
</template>

<script>
  export default {
    name: 'OrderList',
    props: ['orders'],
    emits: ['fetchOrders', 'completeOrder'],
    computed: {
      hasOrders() {
        return this.orders.length > 0
      },
      // Newest first, so the order a customer just placed is at the top of the list.
      sortedOrders() {
        return [...this.orders].sort((a, b) => (b.createdAt || '').localeCompare(a.createdAt || ''))
      }
    },
    methods: {
      fetchOrders() {
        this.$emit('fetchOrders')
      },
      statusLabel(status) {
        return ['Pending', 'Processing', 'Complete'][status] || status
      },
      formatTime(timestamp) {
        return timestamp ? new Date(timestamp).toLocaleString() : ''
      },
      orderTotal(order) {
        let total = 0;
        order.items.forEach(item => {
          total += item.price * item.quantity;
        });
        return total.toFixed(2);
      }
    },
    beforeMount() {
      this.fetchOrders()
    }
  }
</script>

<style scoped>
a {
  color: #0000FF;
  text-decoration: underline;
}

.order-list {
  text-align: left;
}
</style>