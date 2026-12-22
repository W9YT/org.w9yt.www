<script lang="ts">
	import Profile from "../+profile.svelte";

    let {position = "Interim President"} = $props()
</script>


<Profile
    name="Liam Connelly"
    department="Electrical & Computer Engineering; College of Engineering"
    position={position}
    email="liam.connelly@wisc.edu"
    address="1601, Engineering Research Building
    1500 Engineering Drive
    Madison, WI 53706"
    blurb="Graduate student in the department of Electrical & Computer Engineering under Dr. Behdad."
/>