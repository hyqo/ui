<script lang="ts">
    import { Button } from '$lib'
    import type { ComponentProps } from 'svelte'

    const buttonSizes: ComponentProps<Button>['size'][] = ['lg', 'md', 'sm', 'xs']
</script>

<div>
    buttons
    {#each buttonSizes as size}
        <div>
            <label>{size}</label>
            <div class="row">
                <Button {size}>Default</Button>
                <Button {size} variant="secondary">Secondary</Button>
                <Button {size} variant="ghost">Ghost</Button>
                <Button {size} variant="primary">Primary</Button>
            </div>
        </div>
    {/each}
</div>

<style>
    .row {
        display: flex;
        gap: 1ch;
    }
</style>
