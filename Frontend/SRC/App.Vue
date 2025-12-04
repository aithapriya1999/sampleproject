<template>
  <div class="container">
    <div id="tree"></div>

    <div class="sidebar" v-if="selected">
      <button class="close" @click="selected = null">✖</button>
      <h2>{{ selected.name }}</h2>
      <p>{{ selected.description }}</p>
    </div>
  </div>
</template>

<script setup>
import * as d3 from "d3";
import axios from "axios";
import { onMounted, ref } from "vue";

const selected = ref(null);

onMounted(async () => {
  const { data } = await axios.get("http://localhost:5000/api/graph");

  renderTree(data);
});

function renderTree(data) {
  const width = 900;
  const dx = 40;
  const dy = 200;

  const tree = d3.tree().nodeSize([dx, dy]);
  const root = d3.hierarchy(data);

  tree(root);

  const svg = d3
    .select("#tree")
    .append("svg")
    .attr("width", width)
    .attr("height", 500)
    .append("g")
    .attr("transform", "translate(40,40)");

  // Links
  svg
    .append("g")
    .selectAll("path")
    .data(root.links())
    .enter()
    .append("path")
    .attr("fill", "none")
    .attr("stroke", "#999")
    .attr("stroke-width", 2)
    .attr(
      "d",
      d3
        .linkHorizontal()
        .x(d => d.y)
        .y(d => d.x)
    );

  // Nodes
  svg
    .append("g")
    .selectAll("circle")
    .data(root.descendants())
    .enter()
    .append("circle")
    .attr("cx", d => d.y)
    .attr("cy", d => d.x)
    .attr("r", 14)
    .attr("fill", "#4f6df5")
    .style("cursor", "pointer")
    .on("click", (_, d) => {
      selected.value = d.data; // show sidebar
    });

  // Labels
  svg
    .append("g")
    .selectAll("text")
    .data(root.descendants())
    .enter()
    .append("text")
    .attr("x", d => d.y + 20)
    .attr("y", d => d.x + 5)
    .text(d => d.data.name)
    .attr("font-size", 14);
}
</script>

<style>
.container {
  display: flex;
  gap: 20px;
}

#tree {
  flex: 1;
}

.sidebar {
  width: 250px;
  background: #fafafa;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 6px;
}

.close {
  border: none;
  background: none;
  font-size: 18px;
  float: right;
  cursor: pointer;
}
</style>
