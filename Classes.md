# Classes
Simple information about the classes included in the project.

* MainWindow

* Album
* Categories
* Dialog
* DialogT
* Item
* myQLabel

***

## MainWindow

Used classes from Qt: QMainWindow

Parent: QObject

Private:

**bool quiz = 0**  <-- This value controls the Category Dialog. If `quiz` is _true_, Category form sending information about source in to DialogT form.

## Album

Used classes from Qt: QDialog, QVector, QList, QMessageBox

Parent:QObject, public QDialog, private Item

signals:

    void item(QPixmap,QString,QString);

public slots:

    void Reception(QString);

    void Pressed(int);

private:

    void SetupGui(QString &f);
