<script lang="ts">
	import Profile from "../+profile.svelte";

    let {position = "Interim President"} = $props()
</script>


<Profile
    name="Jimmy Chen"
    photo="/assets/profile/chen_jimmy.jpg"
    department="The Information School; College of Computing & Artificial Intelligence"
    position={position}
    email="jchen2785@wisc.edu"
    address="1601, Engineering Research Building
    1500 Engineering Drive
    Madison, WI 53706"
    blurb="I am a master's student from Vancouver, Canada studying Cybersecurity at the iSchool. I got my ticket (ham radio license) in January of 2023 with the 'Basic with Honours' qualification which is similar to the General class license here. Since then, I've mostly played with HTs (handheld radios) and digital modes such as D-STAR. I am really excited to run the club with Liam this semester, make more contacts, and show new people the magic of radio!"
/>