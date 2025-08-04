<script setup lang="ts">
import { onLaunch, onShow, onHide, onError, onExit } from "@dcloudio/uni-app";
onLaunch(() => {
  console.log("App Launch");
});
onShow(() => {
  console.log("App Show");
});
onHide(() => {
  console.log("App Hide");
});
onError((error) => {
  console.error("App Error:", error);
});
onExit(() => {
  console.log("App Exit");
});

</script>
<style></style>
