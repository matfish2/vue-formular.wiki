### Register the component

    Vue.use(VueFormular, options);

### Create the form

For example:

    <vf-form action="process-form" method="POST">
      <vf-status-bar></vf-status-bar>
      <vf-text label="Username:" name="username"></vf-text>
      <vf-password label="Password:" name="password"></vf-password>
      <vf-submit></vf-submit>
    </vf-form>