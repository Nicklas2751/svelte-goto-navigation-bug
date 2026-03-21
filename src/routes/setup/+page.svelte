<script lang="ts">
    import {goto} from "$app/navigation";

    async function finishSetup() {
        //Checking stuff
        console.log("Checking stuff..")
        //Ok all is finished, navigate:
        await goto("/app/dashboard");
    }

</script>
<h1>A setup page example</h1>

Some content ....<br/>
<button on:click={async () => await finishSetup()}>Finish setup</button>
