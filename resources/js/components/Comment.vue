<template>
    <div class="commenter__comment py-4 border-t border-40">
        <div class="font-light text-80 text-sm flex items-center justify-between">
            <div>
                <template v-if="hasCommenter">
                    <a class="link-default" :href="commenterUrl" v-text="commenter"></a>

                    said
                </template>

                <template v-else>
                    Written
                </template>

                {{ date }}
            </div>

            <a class="link-default text-xs font-bold flex-shrink-0" :href="commentUrl" target="_blank">
                View
            </a>
        </div>

        <div class="mt-2" v-html="commentString"></div>
    </div>
</template>

<script>
    require('lodash');
    import moment from 'moment-timezone';

    export default {
        props: {
            comment: {
                type: Object,
                required: true
            }
        },

        computed: {
            commentString() {
                const comment = _.find(this.comment.fields, { attribute: 'comment' }).value;

                const escaped = comment
                    .replace(/&/g, '&amp;')
                    .replace(/</g, '&lt;')
                    .replace(/>/g, '&gt;')
                    .replace(/"/g, '&quot;')
                    .replace(/'/g, '&#039;');

                return escaped.replace(/\n/g, '<br>');
            },

            commenter() {
                return _.find(this.comment.fields, { attribute: 'commenter' }).value;
            },

            commenterUrl() {
                let commenterId = _.find(this.comment.fields, { attribute: 'commenter' }).belongsToId;

                return `${Nova.config("base")}/resources/users/${commenterId}`;
            },

            commentUrl() {
                return `${Nova.config("base")}/resources/comments/${this.comment.id.value}`;
            },

            date() {
                let now = moment();
                let date = moment.utc(_.find(this.comment.fields, { attribute: 'created_at' }).value)
                    .tz(moment.tz.guess());

                if (date.isSame(now, 'minute')) {
                    return 'just now';
                }

                if (date.isSame(now, 'day')) {
                    return `at ${date.format('LT')}`;
                }

                if (date.isSame(now, 'year')) {
                    return `on ${date.format('MMM D')}`;
                }

                return `on ${date.format('ll')}`;
            },

            hasCommenter() {
                return Boolean(this.commenter);
            }
        }
    }
</script>
