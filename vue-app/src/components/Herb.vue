<template>
    <div class="card herb-card">
        <div class="card-body">
            <span class="herb-index">{{ idx }}</span>
            <img
                :src="herbPicUrl(pic)"
                :alt="pic"
                class="herb-pic"
                :title="herb"
                @click.stop="() => ({})"
            />
            <span>{{ herb }}, {{ quantity }} / цена: {{ price }} лв.</span>
        </div>
    </div>
</template>

<script>
export default {
    name: "Herb",
    props: ["idx", "pic", "herb", "quantity", "price"],
    data() {
        return {};
    },
    mounted() {},
    computed: {},
    methods: {
        herbPicUrl(pic) {
            let herbPicUrl = new URL(
                `../assets/images/herbs/${pic}`,
                import.meta.url
            ).href;
            return herbPicUrl;
        },
    },
    watch: {},
};
</script>

<style scoped>
.herb-index {
    display: inline-flex;
    justify-content: center;
    align-items: center;
    width: 36px;
    height: 36px;
    background: #3498db;
    color: white;
    border-radius: 50%;
    font-weight: bold;
    margin-right: 15px;
    flex-shrink: 0;
    box-shadow: 0 2px 5px rgba(52, 152, 219, 0.3);
}
.herb-card {
    opacity: 70%;
}
.herb-pic {
    width: 60px;
    height: 60px;
}
</style>

