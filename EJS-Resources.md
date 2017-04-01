Set custom layout for single render
Just pass layout as render locals object.

    app.get('/', function(req, res) {
      res.render('the-view', { layout: 'specific-layout' });
    );