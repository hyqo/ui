<script lang="ts" generics="Href extends string | undefined = undefined">
    import type { Snippet } from 'svelte'
    import type { HTMLAnchorAttributes, HTMLButtonAttributes } from 'svelte/elements'

    type Props = {
        children?: Snippet
        variant?: 'primary' | 'secondary' | 'default' | 'ghost'
        size?: 'xs' | 'sm' | 'md' | 'lg'
        href?: Href
    } & (Href extends string ? HTMLAnchorAttributes : HTMLButtonAttributes)

    const { children, variant = 'default', size = 'md', href, ...rest }: Props = $props()

    const data = $derived({
        'data-slot': 'button',
        'data-size': size,
        'data-variant': variant,
    })
</script>

{#if href}
    <a {href} class={['button', size, variant]} {...data} {...rest}>{@render children?.()}</a>
{:else}
    <button class={['button', size, variant]} {...data} {...rest}>{@render children?.()}</button>
{/if}

<style>
    .button {
        @layer component {
            appearance: none;

            flex-shrink: 0;

            border: none;
            border-radius: calc(var(--radius) - 2px);

            block-size: calc(var(--spacing) * 9);
            display: inline-flex;
            align-items: center;
            justify-content: center;

            padding-inline: calc(var(--spacing) * 2);
            text-decoration: none;

            &:not(:active) {
                box-shadow: var(--shadow);
            }
        }

        @layer variant {
            &.xs {
                block-size: calc(var(--spacing) * 6);
                padding-inline: calc(var(--spacing) * 2);
                gap: calc(var(--spacing) * 1.3);
            }

            &.sm {
                block-size: calc(var(--spacing) * 8);
                padding-inline: calc(var(--spacing) * 3);
                gap: calc(var(--spacing) * 1.5);
            }

            &.md {
                block-size: calc(var(--spacing) * 9);
                padding-inline: calc(var(--spacing) * 4);
                gap: calc(var(--spacing) * 2);
            }

            &.lg {
                block-size: calc(var(--spacing) * 10);
                padding-inline: calc(var(--spacing) * 4);
                gap: calc(var(--spacing) * 6);
            }

            &.default {
                background: var(--background);
                color: var(--foreground);

                border: 1px solid var(--border);
            }

            &.primary {
                background-color: var(--primary);
                color: var(--primary-foreground);
            }

            &.secondary {
                background-color: var(--secondary);
                color: var(--secondary-foreground);
            }

            &.ghost {
                background-color: transparent;
                box-shadow: none;
            }
        }

        @layer state {
            @media (hover: hover) {
                cursor: pointer;

                &:is(.default, .ghost, .secondary):hover {
                    background-color: oklch(from var(--secondary) calc(l - 0.01) c h);
                }

                &.primary:hover {
                    background-color: color-mix(in oklab, var(--primary) 80%, transparent);
                }
            }
        }
    }
</style>
