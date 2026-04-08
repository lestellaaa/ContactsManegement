using System;
using System.Windows.Forms;

namespace ContactsManegement
{
    public partial class ContactForm : Form
    {
        private TextBox nameTextBox;
        private TextBox phoneNumberTextBox;
        private Button addContactButton;
        private Button removeContactButton;
        private TextBox searchTextBox;
        private Button searchButton;
        private ListBox contactsListBox;

        private void InitializeComponent()
        {
            this.nameTextBox = new TextBox();
            this.phoneNumberTextBox = new TextBox();
            this.addContactButton = new Button();
            this.removeContactButton = new Button();
            this.searchTextBox = new TextBox();
            this.searchButton = new Button();
            this.contactsListBox = new ListBox();

            // Настройки формы
            this.Text = "Управление контактами";
            this.Width = 500;
            this.Height = 400;
            this.StartPosition = FormStartPosition.CenterScreen;
            this.FormBorderStyle = FormBorderStyle.FixedSingle;
            this.MaximizeBox = false;

            // nameTextBox
            this.nameTextBox.Location = new System.Drawing.Point(10, 10);
            this.nameTextBox.Width = 150;
            this.nameTextBox.Text = "Имя";
            this.nameTextBox.Name = "nameTextBox";

            // phoneNumberTextBox
            this.phoneNumberTextBox.Location = new System.Drawing.Point(170, 10);
            this.phoneNumberTextBox.Width = 150;
            this.phoneNumberTextBox.Text = "Телефон";
            this.phoneNumberTextBox.Name = "phoneNumberTextBox";

            // addContactButton
            this.addContactButton.Location = new System.Drawing.Point(10, 40);
            this.addContactButton.Text = "Добавить";
            this.addContactButton.Width = 100;
            this.addContactButton.Name = "addContactButton";
            this.addContactButton.UseVisualStyleBackColor = true;

            // removeContactButton
            this.removeContactButton.Location = new System.Drawing.Point(120, 40);
            this.removeContactButton.Text = "Удалить";
            this.removeContactButton.Width = 100;
            this.removeContactButton.Name = "removeContactButton";
            this.removeContactButton.UseVisualStyleBackColor = true;

            // searchTextBox
            this.searchTextBox.Location = new System.Drawing.Point(10, 70);
            this.searchTextBox.Width = 200;
            this.searchTextBox.Text = "Поиск";
            this.searchTextBox.Name = "searchTextBox";

            // searchButton
            this.searchButton.Location = new System.Drawing.Point(220, 70);
            this.searchButton.Text = "Искать";
            this.searchButton.Width = 80;
            this.searchButton.Name = "searchButton";
            this.searchButton.UseVisualStyleBackColor = true;

            // contactsListBox
            this.contactsListBox.Location = new System.Drawing.Point(10, 100);
            this.contactsListBox.Width = 450;
            this.contactsListBox.Height = 200;
            this.contactsListBox.Name = "contactsListBox";

            // Добавляем элементы на форму
            this.Controls.Add(this.nameTextBox);
            this.Controls.Add(this.phoneNumberTextBox);
            this.Controls.Add(this.addContactButton);
            this.Controls.Add(this.removeContactButton);
            this.Controls.Add(this.searchTextBox);
            this.Controls.Add(this.searchButton);
            this.Controls.Add(this.contactsListBox);
        }
    }
}